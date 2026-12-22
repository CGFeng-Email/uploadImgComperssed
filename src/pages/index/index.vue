<template>
	<p>原始图片：</p>
	<image class="img" :src="originalUrl" mode="widthFix"></image>
	<p>压缩后的图片：</p>
	<image class="img" :src="imageUrl" mode="widthFix"></image>
	<h3>上传图片进行压缩</h3>
	<button @click="onUploadImage">上传</button>
</template>

<script setup>
	import {
		ref
	} from 'vue';

	// 最大宽度：750像素
	var MAX_WIDTH = 750;

	// 最大体积：1MB
	// 1MB = 1024KB，1KB = 1024字节
	var MAX_FILE_SIZE = 1024 * 1024;

	// 小于1MB时，第一次使用的压缩质量
	var SMALL_IMAGE_QUALITY = 50;

	// 大图压缩时依次尝试的质量
	var QUALITY_LIST = [70, 50, 35, 25, 15];

	// 是否正在处理或上传
	let uploading = ref(false);

	// 原始图片地址，用于预览
	let originalUrl = ref('');

	// 压缩后的本地图片地址，用于预览
	let imageUrl = ref('');

	// 只读取文件体积
	const readFileSize = async (filePath) => {
		return new Promise(function(resolve, reject) {
			uni.getFileInfo({
				filePath: filePath,

				success: function(result) {
					resolve(result.size)
				},

				fail: function() {
					reject(new Error('读取文件体积失败'))
				}
			})
		})
	}

	// 读取图片的文件大小、宽度和高度
	const readImageInfo = async (filePath) => {
		var fileSize = await readFileSize(filePath)

		var imageDetail = await new Promise(function(resolve, reject) {
			uni.getImageInfo({
				src: filePath,

				success: function(result) {
					resolve(result)
				},

				fail: function() {
					reject(new Error('读取图片宽高失败'))
				}
			})
		})

		return {
			size: fileSize,
			width: imageDetail.width,
			height: imageDetail.height,
		}
	}

	// 真正调用微信的图片压缩接口
	// 压缩图片
	// sourcePath：原图地址
	// quality：压缩质量
	// needResize：是否需要把宽度缩小到750
	const doCompress = (sourcePath, quality, needResize) => {
		return new Promise(function(resolve) {
			// 先组装基础参数
			var compressParams = {
				src: sourcePath,
				quality: quality,

				// 压缩成功
				success: function(result) {
					console.log('本次压缩成功：', result.tempFilePath)
					resolve(result.tempFilePath)
				},

				// 压缩失败时返回原图，不让流程中断
				fail: function(error) {
					console.warn('本次压缩失败，使用上一步图片：', error)
					resolve(sourcePath)
				}
			}

			// 只有原图宽度超过750时，才指定压缩后的宽度
			// 不指定高度，让系统按照原图比例自动计算
			if (needResize) {
				compressParams.compressedWidth = 750
			}

			uni.compressImage(compressParams)
		})
	}

	// 按照前面约定的规则处理图片
	const compressByRule = async (originalPath, originalInfo) => {
		// 原始宽度
		var originalWidth = originalInfo.width

		// 原始高度
		var originalHeight = originalInfo.height

		// 原始体积
		var originalSize = originalInfo.size

		// 当前图片地址
		var currentPath = originalPath

		// 判断原图宽度是否超过750
		var needResize = originalWidth > MAX_WIDTH

		if (needResize) {
			// 超过750：压缩宽度到750
			// 高度由系统等比例计算
			console.log('宽度超过750，压缩到宽度750')
		} else {
			// 不超过750：宽高都不动，只降低质量
			console.log('宽度没有超过750，尺寸不动，只降低体积')
		}

		// 原图小于1MB
		if (originalSize < MAX_FILE_SIZE) {
			console.log('原图小于1MB，先使用质量50')

			// 第一次使用质量50
			currentPath = await doCompress(
				originalPath,
				SMALL_IMAGE_QUALITY,
				needResize
			)

			// 重新读取压缩后的体积
			var sizeAfterQuality50 = await readFileSize(currentPath)

			console.log('质量50压缩后的体积：', sizeAfterQuality50)

			// 不超过1MB就结束
			if (sizeAfterQuality50 <= MAX_FILE_SIZE) {
				return currentPath
			}

			// 仍然超过1MB，继续降低质量
			var remainingQualityList = [35, 25, 15]

			for (var index = 0; index < remainingQualityList.length; index++) {
				var quality = remainingQualityList[index]

				console.log('仍然超过1MB，继续尝试质量：', quality)

				currentPath = await doCompress(
					originalPath,
					quality,
					needResize
				)

				var currentSize = await readFileSize(currentPath)

				if (currentSize <= MAX_FILE_SIZE) {
					return currentPath
				}
			}

			console.log('前端已经尽量压缩，最终交给后端处理')
			return currentPath
		}

		// 原图等于或大于1MB
		console.log('原图等于或大于1MB，开始压缩')

		// 依次尝试70、50、35、25、15
		for (var i = 0; i < QUALITY_LIST.length; i++) {
			var currentQuality = QUALITY_LIST[i]

			console.log('尝试压缩质量：', currentQuality)

			currentPath = await doCompress(
				originalPath,
				currentQuality,
				needResize
			)

			var compressedSize = await readFileSize(currentPath)

			console.log('当前压缩后的体积：', compressedSize)

			if (compressedSize <= MAX_FILE_SIZE) {
				return currentPath
			}
		}

		console.log('前端压缩后仍超过1MB，交给后端兜底')
		return currentPath
	}
	
	// 上传
	const onUploadImage = async () => {
		// 防止重复点击
		if (uploading.value) {
			return
		}

		uploading.value = true

		try {
			// 选择原图
			var chooseResult = await uni.chooseMedia({
				count: 1,
				mediaType: ['image'],
				sourceType: ['album', 'camera'],
				sizeType: ['original']
			})

			var selectedFile = chooseResult.tempFiles[0]
			var originalPath = selectedFile.tempFilePath

			// 先清空上一次压缩结果
			imageUrl.value = ''

			// 显示原图
			originalUrl.value = originalPath

			uni.showLoading({
				title: '处理中...',
				mask: true
			})

			// 读取原图信息
			var originalInfo = await readImageInfo(originalPath)

			console.log('选择接口返回的宽高：', selectedFile.width, selectedFile.height)
			console.log('原始图片地址：', originalPath)
			console.log('原始体积：', originalInfo.size, '字节')
			console.log('原始宽度：', originalInfo.width, '像素')
			console.log('原始高度：', originalInfo.height, '像素')
			console.log('原始宽高比例：', originalInfo.width / originalInfo.height)

			// 执行压缩
			var finalPath = await compressByRule(originalPath, originalInfo)

			// 读取最终图片的体积和宽高
			var finalInfo = await readImageInfo(finalPath)

			// 显示压缩后的本地图片
			imageUrl.value = finalPath

			console.log('最终图片地址：', finalPath)
			console.log('最终体积：', finalInfo.size, '字节')
			console.log('最终宽度：', finalInfo.width, '像素')
			console.log('最终高度：', finalInfo.height, '像素')
			console.log('最终宽高比例：', finalInfo.width / finalInfo.height)

			uni.hideLoading()

			uni.showToast({
				title: '处理完成',
				icon: 'success'
			})
		} catch (error) {
			uni.hideLoading()

			console.error('上传流程出错：', error)

			uni.showToast({
				title: error.message || '上传失败',
				icon: 'none'
			})
		} finally {
			uploading.value = false
		}
	}
</script>

<style>
	.img {
		width: 100%;
		display: block;
	}
</style>
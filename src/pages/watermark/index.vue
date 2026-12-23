<template>
	<!-- 页面最外层容器 -->
	<view class="page-container">

		<!-- 页面标题 -->
		<view class="page-title">拍照打卡</view>

		<!-- 打卡图片展示区域 -->
		<view class="image-box">

			<!-- 没有图片时显示提示文字 -->
			<view v-if="!checkinImagePath" class="empty-text">
				暂无打卡图片
			</view>

			<!-- 有图片时显示图片 -->
			<image v-else class="checkin-image" :src="checkinImagePath" mode="widthFix" />
		</view>

		<!-- 点击后选择拍照或相册上传 -->
		<button class="main-button" :disabled="isProcessing" @click="chooseImage">
			{{ isProcessing ? '正在处理...' : '拍照 / 上传打卡' }}
		</button>

		<!-- 显示当前处理状态 -->
		<view class="status-text">{{ statusText }}</view>

		<!--
		  离屏画布：
		  1. 不直接显示给用户
		  2. 用来加载原图
		  3. 用来绘制原图、地址和时间
		  4. 最后导出带水印的图片
		-->
		<canvas type="2d" id="watermarkCanvas" class="watermark-canvas" />
	</view>
</template>


<script>
	// ref：创建响应式数据
	// getCurrentInstance：获取当前页面实例和 Canvas 节点
	import {
		ref,
		getCurrentInstance
	} from 'vue';

	export default {
		setup() {
			// 获取当前组件实例
			const instance = getCurrentInstance();

			// 最终带水印图片的临时路径
			const checkinImagePath = ref('');

			// 是否正在处理图片
			const isProcessing = ref(false);

			// 当前处理状态
			const statusText = ref('');

			// 原图路径
			const originalImagePath = ref('')

			// 当前文字地址
			const currentAddress = ref('')

			// 当前打卡时间
			const currentTime = ref('')

			// 当前位置的纬度
			const latitude = ref(0)

			// 当前位置的经度
			const longitude = ref(0)

			// 腾讯位置服务密钥
			// 正式项目建议放在后端，由后端调用地图接口
			const mapKey = ref('请替换成你的地图密钥')

			/**
			 * 补零函数
			 * 数字小于 10 时，在前面补 0
			 * 例如：
			 * 3  -> 03
			 * 9  -> 09
			 * 12 -> 12
			 * 
			 * 原来：2026-12-23 8:5:3
			 * 输入：2026-12-23 08:05:03
			 */
			const padZero = (numberValue) => {
				if (numberValue < 10) {
					return '0' + numberValue
				}
				return String(numberValue)
			}

			// 获取当前时间
			const getCurrentTimeText = () => {
				// 创建当前时间对象
				const nowDate = new Date()

				// 取得年、月、日、时、分、秒
				const year = nowDate.getFullYear()
				const month = padZero(nowDate.getMonth() + 1)
				const day = padZero(nowDate.getDate())
				const hour = padZero(nowDate.getHours())
				const minute = padZero(nowDate.getMinutes())
				const second = padZero(nowDate.getSeconds())

				// 拼接完整时间
				return year + '-' + month + '-' + day +
					' ' + hour + ':' + minute + ':' + second
			}

			// 获取经纬度
			const getCurrentLocation = () => {
				// 使用 Promise 后，可以按顺序执行 “定位、选图、加水印”。
				return new Promise((resolve, reject) => {
					statusText.value = '正在获取位置...'
					// 微信小程序还需要在 `manifest.json` 中声明位置接口：
					uni.getLocation({
						// 使用 gcj02，便于和国内地图接口配合
						type: 'gcj02',

						success: (locationResult) => {
							latitude.value = locationResult.latitude
							longitude.value = locationResult.longitude

							resolve({
								latitude: locationResult.latitude,
								longitude: locationResult.longitude
							})
						},

						fail: (error) => {
							reject(new Error('获取位置失败：' + error.errMsg))
						}
					})
				})
			}

			// 把经纬度转换为文字地址
			const getAddressByLocation = (locationData) => {
				return new Promise((resolve, reject) => {
					statusText.value = '正在解析地址...';
					setTimeout(() => {
						resolve('广州市天河区科韵路福国金大夏');
					}, 1000)

					// uni.request({
					// 	url: 'https://apis.map.qq.com/ws/geocoder/v1/',
					// 	method: 'GET',
					// 	data: {
					// 		// 纬度在前，经度在后
					// 		location: locationData.latitude + ',' + locationData.longitude,
					// 		key: mapKey.value,
					// 		output: 'json'
					// 	},
					// 	success: (requestResult) => {
					// 		if (requestResult.data.status === 0) {
					// 			const address = requestResult.data.result.address

					// 			resolve(address)
					// 		} else {
					// 			reject(
					// 				new Error(
					// 					'地址解析失败：' + requestResult.data.message
					// 				)
					// 			)
					// 		}
					// 	},
					// 	fail: (error) => {
					// 		reject(new Error('地图请求失败：' + error.errMsg))
					// 	}
					// })
				})
			}

			// 加载原图信息
			const getImageInfo = (imagePath) => {
				return new Promise((resolve, reject) => {
					uni.getImageInfo({
						src: imagePath,

						success: (imageInfo) => {
							resolve(imageInfo)
						},

						fail: (error) => {
							reject(new Error('读取图片信息失败：' + error.errMsg))
						}
					})
				})
			}

			// 拆分过长地址
			const splitLongText = (context, text, maxWidth, fontSize) => {

				context.font = fontSize + 'px sans-serif'

				// 保存拆分后的每一行
				const lines = []

				// 当前正在拼接的文字
				let currentLine = ''

				for (let index = 0; index < text.length; index++) {
					// 每次取一个字符
					const character = text.charAt(index)

					// 把字符追加到当前行
					const testLine = currentLine + character

					// 测量当前行的实际宽度
					const measureResult = context.measureText(testLine)

					if (measureResult.width > maxWidth && currentLine !== '') {
						// 当前行太宽，先保存
						lines.push(currentLine)

						// 从当前字符开始新的一行
						currentLine = character
					} else {
						// 当前行还能放下，继续拼接
						currentLine = testLine
					}
				}

				// 保存最后一行
				if (currentLine !== '') {
					lines.push(currentLine)
				}

				return lines
			}

			// 给图片添加水印
			// 给图片添加水印
			const addWatermarkToImage = async (
				imagePath,
				addressText,
				timeText
			) => {
				statusText.value = '正在添加水印...'

				// 读取原图的真实尺寸
				const imageInfo = await getImageInfo(imagePath)

				const imageWidth = imageInfo.width
				const imageHeight = imageInfo.height

				// 获取新版 Canvas 节点
				const canvasNodeResult = await new Promise((resolve, reject) => {
					uni.createSelectorQuery()
						.in(instance.proxy)
						.select('#watermarkCanvas')
						.fields({
							node: true,
							size: true
						})
						.exec((queryResult) => {
							if (
								queryResult &&
								queryResult[0] &&
								queryResult[0].node
							) {
								resolve(queryResult[0])
							} else {
								reject(new Error('找不到水印画布'))
							}
						})
				})

				const canvas = canvasNodeResult.node
				const context = canvas.getContext('2d')

				// 获取设备像素比，保证导出的图片清晰
				const pixelRatioResult = await new Promise((resolve) => {
					uni.getSystemInfo({
						success: (systemInfo) => {
							resolve(systemInfo.pixelRatio || 1)
						},
						fail: () => {
							resolve(1)
						}
					})
				})

				// 设置画布的物理像素尺寸
				canvas.width = imageWidth * pixelRatioResult
				canvas.height = imageHeight * pixelRatioResult

				// 按像素比缩放绘图区域
				context.scale(pixelRatioResult, pixelRatioResult)

				// 创建图片对象并加载原图
				const canvasImage = canvas.createImage()

				await new Promise((resolve, reject) => {
					canvasImage.onload = () => {
						resolve()
					}

					canvasImage.onerror = () => {
						reject(new Error('原图加载到画布失败'))
					}

					canvasImage.src = imageInfo.path
				})

				// 完整绘制原图
				context.drawImage(
					canvasImage,
					0,
					0,
					imageWidth,
					imageHeight
				)

				// 根据原图宽度计算水印字号
				const fontSize = Math.max(
					24,
					Math.round(imageWidth * 0.028)
				)

				// 水印内边距
				const padding = Math.round(fontSize * 0.8)

				// 每一行的高度
				const lineHeight = Math.round(fontSize * 1.5)

				// 水印文字最大宽度
				const maxTextWidth = imageWidth - padding * 2

				// 设置文字样式
				context.font = fontSize + 'px sans-serif'
				context.textBaseline = 'top'

				// 将地址拆成多行
				const addressLines = splitLongText(
					context,
					'地址：' + addressText,
					maxTextWidth,
					fontSize
				)

				// 组合时间和地址
				const allLines = [
					'时间：' + timeText,
					...addressLines
				]

				// 计算底部水印区域
				const boxWidth = imageWidth
				const boxHeight = allLines.length * lineHeight + padding * 2
				const boxX = 0
				const boxY = imageHeight - boxHeight

				// 绘制半透明黑色背景
				context.fillStyle = 'rgba(0, 0, 0, 0.55)'
				context.fillRect(boxX, boxY, boxWidth, boxHeight)

				// 逐行绘制水印
				for (let index = 0; index < allLines.length; index++) {
					const textX = padding
					const textY = boxY + padding + index * lineHeight

					// 绘制黑色阴影
					context.shadowColor = 'rgba(0, 0, 0, 0.9)'
					context.shadowOffsetX = 1
					context.shadowOffsetY = 1
					context.shadowBlur = 2

					// 绘制白色文字
					context.fillStyle = '#FFFFFF'
					context.fillText(allLines[index], textX, textY)
				}

				// 关闭阴影
				context.shadowColor = 'transparent'
				context.shadowOffsetX = 0
				context.shadowOffsetY = 0
				context.shadowBlur = 0

				// 导出带水印的图片
				const exportResult = await new Promise((resolve, reject) => {
					uni.canvasToTempFilePath({
						canvas: canvas,
						x: 0,
						y: 0,
						width: imageWidth,
						height: imageHeight,
						destWidth: imageWidth,
						destHeight: imageHeight,
						fileType: 'jpg',
						quality: 0.95,

						success: (result) => {
							resolve(result.tempFilePath)
						},

						fail: (error) => {
							reject(new Error('导出水印图片失败：' + error.errMsg))
						}
					})
				})

				return exportResult
			}


			// 选择拍照或相册图片
			const chooseImage = async () => {
				console.log('按钮点击成功')

				// 防止重复处理
				if (isProcessing.value) {
					return
				}

				isProcessing.value = true

				try {
					// 先获取位置
					await getCurrentLocation()

					// 再让用户选择拍照或相册
					const imageResult = await new Promise((resolve, reject) => {
						uni.chooseImage({
							count: 1,
							sourceType: ['camera', 'album'],
							sizeType: ['original'],

							success: (result) => {
								resolve(result)
							},

							fail: (error) => {
								reject(new Error('选择图片失败：' + error.errMsg))
							}
						})
					})

					// 取得第一张图片的临时路径
					originalImagePath.value = imageResult.tempFilePaths[0]

					// 获取文字地址
					const address = await getAddressByLocation({
						latitude: latitude.value,
						longitude: longitude.value
					})

					currentAddress.value = address

					// 记录选择图片后的时间
					currentTime.value = getCurrentTimeText()

					// 给图片添加水印
					const watermarkPath = await addWatermarkToImage(
						originalImagePath.value,
						currentAddress.value,
						currentTime.value
					)

					// 显示带水印的图片
					checkinImagePath.value = watermarkPath

					statusText.value = '水印添加成功'

					// 示例：上传到自己的服务器
					// await uploadCheckinImage(watermarkPath)
				} catch (error) {
					statusText.value = error.message
					uni.showToast({
						title: error.message,
						icon: 'none'
					})
				} finally {
					isProcessing.value = false
				}
			}

			return {
				checkinImagePath,
				isProcessing,
				statusText,
				chooseImage
			}
		}
	}
</script>

<style>
	.page-container {
		padding: 30rpx;
		background-color: #f5f5f5;
		min-height: 100vh;
		box-sizing: border-box;
	}

	.page-title {
		margin-bottom: 24rpx;
		color: #222222;
		font-size: 36rpx;
		font-weight: bold;
		text-align: center;
	}

	.image-box {
		width: 100%;
		min-height: 300rpx;
		margin-bottom: 24rpx;
		background-color: #ffffff;
		border-radius: 16rpx;
		display: flex;
		align-items: center;
		justify-content: center;
		overflow: hidden;
	}

	.empty-text {
		color: #999999;
		font-size: 28rpx;
	}

	.checkin-image {
		width: 100%;
		object-fit: contain;
	}

	.main-button {
		width: 100%;
		background-color: #2979ff;
		color: #ffffff;
		border-radius: 12rpx;
	}

	.status-text {
		margin-top: 20rpx;
		color: #666666;
		font-size: 26rpx;
		text-align: center;
	}

	.watermark-canvas {
		position: fixed;
		left: -9999rpx;
		top: 0;
		width: 300px;
		height: 300px;
	}
</style>
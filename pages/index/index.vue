<template>
	<view class="container">
		<view class="header">
			<text class="app-title">极光生活记录</text>
			<view class="card">
				<view class="card-content">
					<text class="label">当前总资产 (元)</text>
					<text class="balance">{{ totalBalance }}</text>
					<view class="row">
						<view class="stat-item">
							<text class="stat-label">本月收入</text>
							<text class="stat-val income">+{{ totalIncome }}</text>
						</view>
						<view class="stat-item">
							<text class="stat-label">本月支出</text>
							<text class="stat-val expense">-{{ totalExpense }}</text>
						</view>
					</view>
				</view>
			</view>
		</view>

		<view class="actions">
			<view class="tab-group">
				<view class="tab" :class="{ active: currentTab === 'all' }" @click="currentTab = 'all'">全部</view>
				<view class="tab" :class="{ active: currentTab === 'expense' }" @click="currentTab = 'expense'">支出</view>
				<view class="tab" :class="{ active: currentTab === 'income' }" @click="currentTab = 'income'">收入</view>
				<view class="tab" :class="{ active: currentTab === 'album' }" @click="currentTab = 'album'">相册</view>
			</view>
		</view>

		<scroll-view v-if="currentTab !== 'album'" scroll-y class="list-container">
			<view v-if="filteredList.length === 0" class="empty-tip">
				<text>空空如也，去记一笔吧 ~</text>
			</view>
			
			<view v-for="(item, index) in filteredList" :key="item.id" class="list-item-wrap">
				<view class="list-item-top">
					<view class="item-left">
						<view class="icon-box" :class="item.type">
							<text class="icon-text">{{ item.category.substring(0,1) }}</text>
						</view>
						<view class="item-info">
							<text class="item-cat">{{ item.category }}</text>
							<text class="item-date">{{ item.date }}</text>
						</view>
					</view>
					<view class="item-right">
						<text class="item-amount" :class="item.type">
							{{ item.type === 'expense' ? '-' : '+' }}{{ item.amount }}
						</text>
						<view class="delete-btn" @click.stop="confirmDelete(item.id)">×</view>
					</view>
				</view>
				<view v-if="item.photos && item.photos.length > 0" class="bill-photos">
					<image 
						v-for="(p, idx) in item.photos" 
						:key="idx" 
						:src="p" 
						mode="aspectFill" 
						class="bill-img"
						@click="previewImage(item.photos, idx)"
					></image>
				</view>
			</view>
			<view style="height: 180rpx;"></view>
		</scroll-view>

		<scroll-view v-else scroll-y class="list-container">
			<view class="album-grid">
				<view 
					v-for="(photo, index) in albumList" 
					:key="index" 
					class="album-item"
					@click="previewImage(albumList, index)"
				>
					<image :src="photo" mode="aspectFill" class="album-img"></image>
					<view class="album-del-btn" @click.stop="deleteAlbumPhoto(index)">×</view>
				</view>
				<view class="album-item add-btn" @click="addToAlbum">
					<text class="add-icon">+</text>
				</view>
			</view>
			<view v-if="albumList.length === 0" class="empty-tip">
				<text>这里是你的生活相册，\n点 + 号存点照片吧</text>
			</view>
			<view style="height: 180rpx;"></view>
		</scroll-view>

		<view class="fab" @click="openModal" v-if="currentTab !== 'album'">
			<text class="fab-icon">+</text>
		</view>

		<view v-if="showModal" class="modal-mask">
			<view class="modal-content">
				<text class="modal-title">记一笔</text>
				<view class="type-switch">
					<view class="switch-item" :class="{ active: form.type === 'expense' }" @click="switchType('expense')">支出</view>
					<view class="switch-item" :class="{ active: form.type === 'income' }" @click="switchType('income')">收入</view>
				</view>
				
				<view class="cat-label-tip">长按标签可删除</view>
				<scroll-view scroll-y style="max-height: 240rpx;">
					<view class="category-grid">
						<view 
							v-for="(cat, idx) in currentCategories" 
							:key="idx" 
							class="cat-chip" 
							:class="{ selected: form.category === cat }" 
							@click="form.category = cat"
							@longpress="deleteCategory(idx)" 
						>
							{{ cat }}
						</view>
						<view class="cat-chip add-cat-btn" @click="showAddCategoryModal">+ 添加</view>
					</view>
				</scroll-view>

				<input class="input-field" type="digit" v-model="form.amount" placeholder="0.00" placeholder-class="ph-style" />
				
				<view class="photo-uploader">
					<view class="photo-list">
						<view v-for="(path, idx) in form.tempPhotos" :key="idx" class="photo-preview">
							<image :src="path" mode="aspectFill" class="preview-img"></image>
							<view class="remove-photo" @click.stop="removeTempPhoto(idx)">×</view>
						</view>
						<view class="add-photo-btn" @click="chooseImages" v-if="form.tempPhotos.length < 9"><text>+</text></view>
					</view>
				</view>
				
				<view class="modal-actions">
					<button class="btn-cancel" @click="closeModal">取消</button>
					<button class="btn-confirm" @click="addItem">保存</button>
				</view>
			</view>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				list: [],
				albumList: [],
				currentTab: 'all',
				showModal: false,
				form: {
					type: 'expense',
					category: '',
					amount: '',
					tempPhotos: []
				},
				expenseCats: ['餐饮', '交通', '购物', '娱乐', '居住', '医疗', '其它'],
				incomeCats: ['工资', '兼职', '红包', '其它']
			}
		},
		onLoad() {
			this.loadData()
		},
		computed: {
			currentCategories() { return this.form.type === 'expense' ? this.expenseCats : this.incomeCats },
			filteredList() {
				if (this.currentTab === 'all' || this.currentTab === 'album') return this.list
				return this.list.filter(item => item.type === this.currentTab)
			},
			totalIncome() { return this.list.filter(i => i.type === 'income').reduce((sum, i) => sum + Number(i.amount), 0).toFixed(2) },
			totalExpense() { return this.list.filter(i => i.type === 'expense').reduce((sum, i) => sum + Number(i.amount), 0).toFixed(2) },
			totalBalance() { return (this.totalIncome - this.totalExpense).toFixed(2) }
		},
		methods: {
			loadData() {
				const savedList = uni.getStorageSync('aurora_data_list')
				if (savedList) this.list = JSON.parse(savedList)
				const savedAlbum = uni.getStorageSync('aurora_data_album')
				if (savedAlbum) this.albumList = JSON.parse(savedAlbum)
				// 读取保存的分类
				const savedExCats = uni.getStorageSync('aurora_ex_cats')
				const savedInCats = uni.getStorageSync('aurora_in_cats')
				if (savedExCats) this.expenseCats = JSON.parse(savedExCats)
				if (savedInCats) this.incomeCats = JSON.parse(savedInCats)
			},
			saveList() { uni.setStorageSync('aurora_data_list', JSON.stringify(this.list)) },
			saveAlbum() { uni.setStorageSync('aurora_data_album', JSON.stringify(this.albumList)) },
			saveCats() { 
				uni.setStorageSync('aurora_ex_cats', JSON.stringify(this.expenseCats))
				uni.setStorageSync('aurora_in_cats', JSON.stringify(this.incomeCats))
			},

			// --- 核心修复：删除分类 ---
			deleteCategory(index) {
				// 预设分类不建议全删完，至少留一个，这里不做强制限制，但给提示
				const targetCat = this.form.type === 'expense' ? this.expenseCats[index] : this.incomeCats[index]
				uni.showModal({
					title: '删除分类',
					content: `确定要删除 "${targetCat}" 吗？`,
					confirmColor: '#ef4444',
					success: (res) => {
						if (res.confirm) {
							if (this.form.type === 'expense') {
								this.expenseCats.splice(index, 1)
								// 如果删掉了当前选中的，重置选中
								if(this.form.category === targetCat) this.form.category = this.expenseCats[0] || ''
							} else {
								this.incomeCats.splice(index, 1)
								if(this.form.category === targetCat) this.form.category = this.incomeCats[0] || ''
							}
							this.saveCats() // 立即保存
							uni.showToast({ title: '已删除', icon: 'none' })
						}
					}
				})
			},

			// --- 相册功能 ---
			addToAlbum() {
				uni.chooseImage({
					count: 9,
					success: (res) => {
						this.albumList = [...res.tempFilePaths, ...this.albumList]
						this.saveAlbum()
						uni.showToast({ title: '已存入' })
					}
				})
			},
			deleteAlbumPhoto(index) {
				uni.showModal({
					title: '提示',
					content: '删除这张照片？',
					confirmColor: '#ef4444',
					success: (res) => {
						if (res.confirm) {
							this.albumList.splice(index, 1)
							this.saveAlbum()
						}
					}
				})
			},

			// --- 基础功能 ---
			previewImage(urls, current) { uni.previewImage({ urls, current }) },
			openModal() {
				this.showModal = true
				if(!this.form.category) this.form.category = this.expenseCats[0]
			},
			closeModal() {
				this.showModal = false
				this.form.amount = ''
				this.form.tempPhotos = []
			},
			switchType(type) {
				this.form.type = type
				this.form.category = type === 'expense' ? (this.expenseCats[0]||'') : (this.incomeCats[0]||'')
			},
			showAddCategoryModal() {
				uni.showModal({
					title: '添加分类',
					editable: true,
					placeholderText: '输入分类名 (如: 奶茶)',
					success: (res) => {
						if (res.confirm && res.content) {
							const name = res.content.trim().substring(0, 6)
							if(!name) return
							if(this.form.type === 'expense') this.expenseCats.push(name)
							else this.incomeCats.push(name)
							this.form.category = name // 自动选中新加的
							this.saveCats()
						}
					}
				})
			},
			chooseImages() {
				uni.chooseImage({
					count: 9 - this.form.tempPhotos.length,
					success: (res) => this.form.tempPhotos = [...this.form.tempPhotos, ...res.tempFilePaths]
				})
			},
			removeTempPhoto(idx) { this.form.tempPhotos.splice(idx, 1) },
			addItem() {
				if (!this.form.amount) return uni.showToast({title:'请输入金额',icon:'none'})
				const now = new Date()
				this.list.unshift({
					id: Date.now(),
					type: this.form.type,
					category: this.form.category,
					amount: Number(this.form.amount).toFixed(2),
					photos: [...this.form.tempPhotos],
					date: `${now.getMonth()+1}月${now.getDate()}日`
				})
				this.saveList()
				this.closeModal()
			},
			confirmDelete(id) {
				uni.showModal({
					title: '提示', content: '删除这条记录？', confirmColor: '#ef4444',
					success: (res) => {
						if(res.confirm) {
							this.list = this.list.filter(i => i.id !== id)
							this.saveList()
						}
					}
				})
			}
		}
	}
</script>

<style>
	page { background-color: #0f172a; color: #fff; font-family: sans-serif; }
	.container { padding: 30rpx; }
	
	.app-title { font-size: 32rpx; color: #94a3b8; font-weight: bold; margin-bottom: 20rpx; display: block;}
	.card { background: linear-gradient(135deg, #6366f1, #a855f7); border-radius: 32rpx; padding: 40rpx; margin-bottom: 40rpx; box-shadow: 0 10rpx 30rpx rgba(168,85,247,0.3); }
	.balance { font-size: 60rpx; font-weight: bold; display: block; margin: 10rpx 0 20rpx; }
	.row { display: flex; justify-content: space-between; border-top: 1px solid rgba(255,255,255,0.1); padding-top: 20rpx; }
	.stat-label { font-size: 24rpx; opacity: 0.8; }
	.stat-val { font-size: 32rpx; font-weight: bold; }
	
	.tab-group { display: flex; background: #1e293b; padding: 8rpx; border-radius: 20rpx; margin-bottom: 30rpx; }
	.tab { flex: 1; text-align: center; padding: 16rpx 0; font-size: 28rpx; color: #64748b; border-radius: 16rpx; transition: 0.3s; }
	.tab.active { background: #334155; color: #fff; font-weight: bold; }

	.list-container { height: calc(100vh - 580rpx); }
	.list-item-wrap { background: #1e293b; padding: 30rpx; border-radius: 24rpx; margin-bottom: 20rpx; }
	.list-item-top { display: flex; justify-content: space-between; align-items: center; }
	.item-left { display: flex; align-items: center; }
	.icon-box { width: 80rpx; height: 80rpx; background: rgba(255,255,255,0.1); border-radius: 20rpx; display: flex; justify-content: center; align-items: center; margin-right: 20rpx; font-weight: bold; font-size: 36rpx; }
	.icon-box.income { color: #10b981; background: rgba(16,185,129,0.15); }
	.icon-box.expense { color: #ef4444; background: rgba(239,68,68,0.15); }
	.item-cat { font-weight: bold; font-size: 30rpx; display: block;}
	.item-date { font-size: 24rpx; color: #64748b; }
	.item-amount { font-size: 34rpx; font-weight: bold; margin-right: 20rpx; }
	.item-amount.income { color: #10b981; }
	.item-amount.expense { color: #ef4444; }
	.delete-btn { width: 50rpx; height: 50rpx; background: rgba(255,255,255,0.05); border-radius: 50%; text-align: center; line-height: 45rpx; color: #94a3b8; font-size: 36rpx; }
	
	.bill-photos { display: flex; gap: 10rpx; margin-top: 20rpx; overflow-x: auto; }
	.bill-img { width: 100rpx; height: 100rpx; border-radius: 12rpx; flex-shrink: 0; }

	/* 相册网格 */
	.album-grid { display: flex; flex-wrap: wrap; gap: 10rpx; }
	.album-item { width: calc(33.33% - 7rpx); height: 220rpx; border-radius: 8rpx; overflow: hidden; position: relative; background: #334155; }
	.album-img { width: 100%; height: 100%; }
	/* 相册里的删除按钮 */
	.album-del-btn { position: absolute; top: 0; right: 0; width: 50rpx; height: 50rpx; background: rgba(239, 68, 68, 0.8); color: #fff; border-bottom-left-radius: 12rpx; display: flex; justify-content: center; align-items: center; z-index: 10; font-size: 32rpx;}

	.add-btn { display: flex; justify-content: center; align-items: center; border: 2px dashed #475569; background: transparent; }
	.add-icon { font-size: 80rpx; color: #475569; margin-top: -10rpx; }

	/* 弹窗 */
	.fab { position: fixed; bottom: 80rpx; right: 40rpx; width: 100rpx; height: 100rpx; background: linear-gradient(135deg, #6366f1, #a855f7); border-radius: 50%; display: flex; justify-content: center; align-items: center; box-shadow: 0 10rpx 20rpx rgba(168,85,247,0.4); z-index: 99;}
	.fab-icon { font-size: 60rpx; color: #fff; margin-top: -8rpx; }
	.modal-mask { position: fixed; top: 0; left: 0; right: 0; bottom: 0; background: rgba(0,0,0,0.8); z-index: 100; display: flex; justify-content: center; align-items: center; backdrop-filter: blur(5px); }
	.modal-content { width: 600rpx; background: #1e293b; padding: 40rpx; border-radius: 30rpx; }
	.type-switch { display: flex; background: #0f172a; padding: 6rpx; border-radius: 16rpx; margin-bottom: 20rpx; }
	.switch-item { flex: 1; text-align: center; padding: 14rpx; border-radius: 12rpx; font-size: 28rpx; color: #64748b; }
	.switch-item.active { background: #334155; color: #fff; font-weight: bold; }
	
	.cat-label-tip { font-size: 22rpx; color: #64748b; margin-bottom: 10rpx; text-align: right; }
	.category-grid { display: flex; flex-wrap: wrap; gap: 16rpx; padding-bottom: 20rpx; }
	.cat-chip { padding: 10rpx 24rpx; background: #0f172a; color: #94a3b8; border-radius: 10rpx; font-size: 26rpx; border: 1px solid transparent; }
	.cat-chip.selected { background: rgba(99,102,241,0.2); color: #818cf8; font-weight: bold; border-color: #6366f1; }
	
	.input-field { background: #0f172a; height: 90rpx; border-radius: 16rpx; margin: 20rpx 0; padding: 0 20rpx; font-size: 32rpx; font-weight: bold; }
	.photo-list { display: flex; gap: 16rpx; margin-bottom: 30rpx; }
	.photo-preview, .add-photo-btn { width: 110rpx; height: 110rpx; border-radius: 12rpx; overflow: hidden; position: relative; }
	.add-photo-btn { border: 2px dashed #334155; display: flex; justify-content: center; align-items: center; font-size: 50rpx; color: #334155; }
	.preview-img { width: 100%; height: 100%; }
	.remove-photo { position: absolute; top: 0; right: 0; width: 36rpx; height: 36rpx; background: rgba(0,0,0,0.6); color: #fff; text-align: center; line-height: 36rpx; border-bottom-left-radius: 8rpx; }
	.modal-actions { display: flex; gap: 20rpx; }
	.btn-cancel, .btn-confirm { flex: 1; height: 80rpx; line-height: 80rpx; border-radius: 16rpx; font-size: 30rpx; border: none; font-weight: bold; }
	.btn-cancel { background: #334155; color: #94a3b8; }
	.btn-confirm { background: #6366f1; color: #fff; }
	.empty-tip { text-align: center; color: #475569; margin-top: 100rpx; line-height: 1.6; }
</style>
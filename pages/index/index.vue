<template>
	<view class="container">
		<!-- 顶部标题与周次显示 -->
		<view class="header">
			<view class="header-left">
				<text class="title">📚 课程表</text>
			</view>
			<view class="header-actions">
				<view class="header-btn" @tap="exportData" title="导出数据">📤</view>
				<view class="header-btn" @tap="importData" title="导入数据">📥</view>
				<view class="week-toggle">
					<view class="toggle-item" :class="{ active: currentView === 'single' }" @tap="switchView('single')">单周</view>
					<view class="toggle-item" :class="{ active: currentView === 'double' }" @tap="switchView('double')">双周</view>
				</view>
			</view>
		</view>

		<!-- 搜索栏（移到周次卡片上方） -->
		<view class="search-bar">
			<input class="search-input" type="text" v-model="keyword" placeholder="搜索课程、教师或地点" @confirm="searchCourses" />
			<view class="search-btn" @tap="searchCourses">搜索</view>
		</view>

		<!-- ===== 周次信息卡片 ===== -->
		<view class="week-hero">
			<view class="week-hero-content">
				<view class="week-number-display">
					<text class="week-number-big">第 {{ currentWeekNumber }} 周</text>
					<view class="week-parity-badge" :class="currentWeekParity === 'single' ? 'parity-single' : 'parity-double'">
						<text class="parity-icon">{{ currentWeekParity === 'single' ? '📗' : '📘' }}</text>
						<text class="parity-text">{{ currentWeekParity === 'single' ? '单周' : '双周' }}</text>
					</view>
				</view>
				<view class="week-date-range">
					<text class="date-icon">📅</text>
					<text class="date-text">{{ weekStartDate }} ~ {{ weekEndDate }}</text>
				</view>
				<!-- 进度条区域 -->
				<view class="progress-section">
					<view class="progress-item">
						<view class="progress-label">
							<text class="progress-label-text">本周已过</text>
							<text class="progress-label-value">{{ weekProgress }}%</text>
						</view>
						<view class="progress-bar">
							<view class="progress-fill" :style="{ width: weekProgress + '%' }"></view>
						</view>
					</view>
					<view class="progress-item">
						<view class="progress-label">
							<text class="progress-label-text">本学期已过</text>
							<text class="progress-label-value">{{ semesterProgress }}%</text>
						</view>
						<view class="progress-bar">
							<view class="progress-fill semester-fill" :style="{ width: semesterProgress + '%' }"></view>
						</view>
					</view>
				</view>
			</view>
		</view>

		<!-- 课程列表 -->
		<scroll-view class="course-list" scroll-y :style="{ height: listHeight + 'px' }">
			<view v-if="filteredCourses.length === 0" class="empty-state">
				<text>📭 暂无课程</text>
				<text class="sub-text">点击右下角「+」添加你的第一节课</text>
			</view>
			<view class="course-card" v-for="course in filteredCourses" :key="course.id">
				<view class="card-header">
					<text class="course-name">{{ course.name }}</text>
					<text class="week-badge" :class="course.weekType === 'both' ? 'badge-both' : course.weekType === 'single' ? 'badge-single' : 'badge-double'">
						{{ course.weekType === 'both' ? '单双周' : course.weekType === 'single' ? '单周' : '双周' }}
					</text>
				</view>
				<view class="card-body">
					<view class="info-item"><text class="label">👨‍🏫</text><text class="value">{{ course.teacher }}</text></view>
					<view class="info-item"><text class="label">📍</text><text class="value">{{ currentWeekParity === 'single' ? (course.singleLocation || course.location) : (course.doubleLocation || course.location) }}</text></view>
					<view class="info-item"><text class="label">⏰</text><text class="value">{{ currentWeekParity === 'single' ? (course.singleTime || course.time) : (course.doubleTime || course.time) }}</text></view>
				</view>
				<view class="card-detail" v-if="course.weekType === 'both'">
					<view class="detail-row">
						<text class="detail-label">📗 单周</text>
						<text class="detail-value">{{ course.singleTime || course.time || '—' }} · {{ course.singleLocation || course.location || '—' }}</text>
					</view>
					<view class="detail-row">
						<text class="detail-label">📘 双周</text>
						<text class="detail-value">{{ course.doubleTime || course.time || '—' }} · {{ course.doubleLocation || course.location || '—' }}</text>
					</view>
				</view>
				<view class="card-detail" v-else>
					<view class="detail-row">
						<text class="detail-label">📅 上课</text>
						<text class="detail-value">{{ course.weekType === 'single' ? (course.singleTime || course.time) : (course.doubleTime || course.time) }} · {{ course.weekType === 'single' ? (course.singleLocation || course.location) : (course.doubleLocation || course.location) }}</text>
					</view>
				</view>
				<view class="card-footer">
					<view class="card-actions">
						<view class="action-btn edit-btn" @tap="openEditModal(course)">✏️ 修改</view>
						<view class="action-btn delete-btn" @tap="deleteCourse(course.id)">🗑️ 删除</view>
					</view>
				</view>
			</view>
		</scroll-view>

		<!-- 底部浮动添加按钮 -->
		<view class="fab" @tap="openAddModal">
			<text class="fab-icon">+</text>
		</view>

		<!-- ========== 弹窗 ========== -->
		<view class="modal-mask" v-if="showModal" @tap="closeModal">
			<view class="modal-content" @tap.stop>
				<view class="modal-header">
					<text class="modal-title">{{ isEditMode ? '✏️ 修改课程' : '📖 添加课程' }}</text>
					<view class="modal-close" @tap="closeModal">✕</view>
				</view>

				<view class="modal-body">
					<view class="modal-field">
						<text class="field-label">课程名称 <text class="required">*</text></text>
						<input class="field-input" type="text" v-model="form.name" placeholder="请输入课程名称" />
					</view>

					<view class="modal-field">
						<text class="field-label">任课教师</text>
						<input class="field-input" type="text" v-model="form.teacher" placeholder="请输入任课教师" />
					</view>

					<view class="modal-field">
						<text class="field-label">上课周次 <text class="required">*</text></text>
						<view class="week-type-selector">
							<view class="week-type-option" :class="{ active: form.weekType === 'single' }" @tap="selectWeekType('single')">
								<text>📗 仅单周</text>
								<text class="week-type-desc">只在单周上课</text>
							</view>
							<view class="week-type-option" :class="{ active: form.weekType === 'double' }" @tap="selectWeekType('double')">
								<text>📘 仅双周</text>
								<text class="week-type-desc">只在双周上课</text>
							</view>
							<view class="week-type-option" :class="{ active: form.weekType === 'both' }" @tap="selectWeekType('both')">
								<text>🔄 单双周</text>
								<text class="week-type-desc">单周双周都上</text>
							</view>
						</view>
					</view>

					<view class="modal-field week-detail-field" v-if="form.weekType === 'single' || form.weekType === 'both'">
						<text class="field-label">📗 单周上课信息</text>
						<view class="detail-row-input">
							<input class="field-input half" type="text" v-model="form.singleTime" placeholder="时间" />
							<input class="field-input half" type="text" v-model="form.singleLocation" placeholder="地点" />
						</view>
					</view>

					<view class="modal-field week-detail-field" v-if="form.weekType === 'double' || form.weekType === 'both'">
						<text class="field-label">📘 双周上课信息</text>
						<view class="detail-row-input">
							<input class="field-input half" type="text" v-model="form.doubleTime" placeholder="时间" />
							<input class="field-input half" type="text" v-model="form.doubleLocation" placeholder="地点" />
						</view>
					</view>

					<view class="modal-field" v-if="form.weekType === 'single' || form.weekType === 'double'">
						<text class="field-label">通用上课信息</text>
						<view class="detail-row-input">
							<input class="field-input half" type="text" v-model="form.time" placeholder="时间" />
							<input class="field-input half" type="text" v-model="form.location" placeholder="地点" />
						</view>
						<text class="hint-text">💡 提示：选择「单双周」可分别为单周和双周设置不同时间/地点</text>
					</view>

					<view class="modal-hint">
						<text>💡 当前为第 {{ currentWeekNumber }} 周（{{ currentWeekParity === 'single' ? '单周' : '双周' }}）</text>
					</view>
				</view>

				<view class="modal-footer">
					<view class="modal-btn cancel-btn" @tap="closeModal">取消</view>
					<view class="modal-btn confirm-btn" @tap="submitCourse">{{ isEditMode ? '更新' : '添加' }}</view>
				</view>
			</view>
		</view>

		<!-- 隐藏的文件选择器 -->
		<input type="file" id="fileInput" style="display:none" @change="handleFileImport" accept=".json" />
	</view>
</template>

<script>
	export default {
		data() {
			return {
				courses: [],
				nextId: 1,
				currentView: 'single',
				keyword: '',
				showModal: false,
				isEditMode: false,
				editingId: null,
				form: {
					name: '',
					teacher: '',
					weekType: 'single',
					singleTime: '',
					singleLocation: '',
					doubleTime: '',
					doubleLocation: '',
					time: '',
					location: ''
				},
				listHeight: 0,
				// 每学期总周数
				totalWeeks: 20,
				weekConfig: {
					startDate: null,
					currentWeek: 1,
					parity: 'single'
				}
			}
		},
		computed: {
			currentWeekNumber() {
				return this.weekConfig.currentWeek || 1;
			},
			currentWeekParity() {
				return this.weekConfig.parity || 'single';
			},
			weekStartDate() {
				if (!this.weekConfig.startDate) return '请设置';
				const start = new Date(this.weekConfig.startDate);
				const weekOffset = (this.currentWeekNumber - 1) * 7;
				const weekStart = new Date(start);
				weekStart.setDate(weekStart.getDate() + weekOffset);
				return this.formatDate(weekStart);
			},
			weekEndDate() {
				if (!this.weekConfig.startDate) return '请设置';
				const start = new Date(this.weekConfig.startDate);
				const weekOffset = (this.currentWeekNumber - 1) * 7;
				const weekEnd = new Date(start);
				weekEnd.setDate(weekEnd.getDate() + weekOffset + 6);
				return this.formatDate(weekEnd);
			},
			// 本周已过百分比（周一到周日）
			weekProgress() {
				const today = new Date();
				const dayOfWeek = today.getDay();
				const dayIndex = dayOfWeek === 0 ? 7 : dayOfWeek;
				return Math.min(100, Math.round(((dayIndex - 1) / 7) * 100));
			},
			// 本学期已过百分比（固定20周）
			semesterProgress() {
				const current = this.currentWeekNumber;
				return Math.min(100, Math.round((current / this.totalWeeks) * 100));
			},
			filteredCourses() {
				let list = this.courses.filter(c => {
					if (c.weekType === 'both') return true;
					return c.weekType === this.currentView;
				});
				if (this.keyword.trim()) {
					const kw = this.keyword.trim().toLowerCase();
					list = list.filter(c =>
						c.name.toLowerCase().includes(kw) ||
						c.teacher.toLowerCase().includes(kw) ||
						(c.singleLocation || c.location || '').toLowerCase().includes(kw) ||
						(c.doubleLocation || c.location || '').toLowerCase().includes(kw)
					);
				}
				return list;
			}
		},
		methods: {
			formatDate(date) {
				const m = (date.getMonth() + 1).toString().padStart(2, '0');
				const d = date.getDate().toString().padStart(2, '0');
				return `${m}月${d}日`;
			},
			
			calculateCurrentWeek() {
				const config = uni.getStorageSync('weekConfig');
				if (config) {
					try {
						const parsed = JSON.parse(config);
						this.weekConfig = parsed;
						this.updateWeekNumber();
						return;
					} catch (e) {}
				}
				const today = new Date();
				today.setHours(0, 0, 0, 0);
				const dayOfWeek = today.getDay();
				const diff = dayOfWeek === 0 ? 6 : dayOfWeek - 1;
				const monday = new Date(today);
				monday.setDate(today.getDate() - diff);
				this.weekConfig.startDate = monday.toISOString().split('T')[0];
				this.weekConfig.currentWeek = 1;
				this.weekConfig.parity = 'single';
				this.saveWeekConfig();
			},
			
			updateWeekNumber() {
				if (!this.weekConfig.startDate) return;
				const startDate = new Date(this.weekConfig.startDate);
				startDate.setHours(0, 0, 0, 0);
				const today = new Date();
				today.setHours(0, 0, 0, 0);
				const diffDays = Math.floor((today - startDate) / (1000 * 60 * 60 * 24));
				const weekNumber = Math.floor(diffDays / 7) + 1;
				this.weekConfig.currentWeek = Math.min(this.totalWeeks, Math.max(1, weekNumber));
				this.weekConfig.parity = (this.weekConfig.currentWeek % 2 === 1) ? 'single' : 'double';
				this.currentView = this.weekConfig.parity;
				this.saveWeekConfig();
			},
			
			saveWeekConfig() {
				try {
					uni.setStorageSync('weekConfig', JSON.stringify(this.weekConfig));
				} catch (e) {}
			},

			saveToStorage() {
				try {
					const data = {
						courses: this.courses,
						nextId: this.nextId,
						version: '3.0',
						updateTime: new Date().toISOString()
					};
					uni.setStorageSync('courseData', JSON.stringify(data));
					uni.setStorageSync('courses', this.courses);
					uni.setStorageSync('nextId', this.nextId);
				} catch (e) {}
			},

			loadFromStorage() {
				try {
					const storedData = uni.getStorageSync('courseData');
					if (storedData) {
						const parsed = JSON.parse(storedData);
						if (parsed.courses && Array.isArray(parsed.courses) && parsed.courses.length > 0) {
							this.courses = parsed.courses;
							this.nextId = parsed.nextId || Math.max(...parsed.courses.map(c => c.id), 0) + 1;
							return;
						}
					}
					const stored = uni.getStorageSync('courses');
					const storedId = uni.getStorageSync('nextId');
					if (stored && Array.isArray(stored) && stored.length > 0) {
						this.courses = stored;
						this.nextId = storedId || Math.max(...stored.map(c => c.id), 0) + 1;
						return;
					}
					this.initDemoData();
				} catch (e) {
					this.initDemoData();
				}
			},

			initDemoData() {
				this.courses = [
					{ 
						id: 1, name: '高等数学', teacher: '张教授', weekType: 'single',
						singleTime: '周一 1-2节', singleLocation: '教3-101',
						doubleTime: '', doubleLocation: '',
						time: '周一 1-2节', location: '教3-101'
					},
					{ 
						id: 2, name: '大学英语', teacher: '李老师', weekType: 'double',
						singleTime: '', singleLocation: '',
						doubleTime: '周三 3-4节', doubleLocation: '教2-205',
						time: '周三 3-4节', location: '教2-205'
					},
					{ 
						id: 3, name: '数据结构', teacher: '王老师', weekType: 'both',
						singleTime: '周五 5-6节', singleLocation: '实验楼 302',
						doubleTime: '周二 7-8节', doubleLocation: '实验楼 401',
						time: '周五 5-6节', location: '实验楼 302'
					}
				];
				this.nextId = 4;
				this.saveToStorage();
			},

			exportData() {
				try {
					const data = {
						courses: this.courses,
						nextId: this.nextId,
						version: '3.0',
						exportTime: new Date().toLocaleString(),
						total: this.courses.length
					};
					const jsonStr = JSON.stringify(data, null, 2);
					// #ifdef APP-PLUS
					const fileName = `课程表备份_${new Date().toISOString().slice(0,10)}.json`;
					const filePath = plus.io.convertLocalFileSystemURL(`_doc/${fileName}`);
					plus.io.writeFile({
						filename: filePath,
						data: jsonStr,
						success: () => {
							uni.showToast({ title: `✅ 已导出 ${this.courses.length} 门课程`, icon: 'success' });
							plus.share.send({
								content: `课程表备份 (${this.courses.length}门课程)`,
								files: [filePath]
							});
						},
						fail: () => { this.copyToClipboard(jsonStr); }
					});
					// #endif
					// #ifndef APP-PLUS
					this.downloadJson(jsonStr, `课程表备份_${new Date().toISOString().slice(0,10)}.json`);
					// #endif
				} catch (e) {
					uni.showToast({ title: '导出失败', icon: 'none' });
				}
			},

			downloadJson(data, fileName) {
				const blob = new Blob([data], { type: 'application/json' });
				const url = URL.createObjectURL(blob);
				const a = document.createElement('a');
				a.href = url;
				a.download = fileName;
				document.body.appendChild(a);
				a.click();
				document.body.removeChild(a);
				URL.revokeObjectURL(url);
				uni.showToast({ title: '✅ 导出成功', icon: 'success' });
			},

			copyToClipboard(text) {
				uni.setClipboardData({
					data: text,
					success: () => {
						uni.showToast({ title: '📋 数据已复制到剪贴板', icon: 'success' });
					}
				});
			},

			importData() {
				uni.showModal({
					title: '导入数据',
					content: '导入将覆盖当前所有数据，请确保已备份。是否继续？',
					success: (res) => {
						if (res.confirm) {
							// #ifdef APP-PLUS
							this.importFromFile();
							// #endif
							// #ifndef APP-PLUS
							document.getElementById('fileInput').click();
							// #endif
						}
					}
				});
			},

			importFromFile() {
				// #ifdef APP-PLUS
				plus.io.chooseFile({
					title: '选择备份文件',
					filter: 'json',
					success: (res) => {
						const filePath = res.files[0].fullPath;
						plus.io.readFile({
							filename: filePath,
							success: (data) => { this.processImportData(data); },
							fail: () => { uni.showToast({ title: '读取文件失败', icon: 'none' }); }
						});
					}
				});
				// #endif
			},

			handleFileImport(event) {
				const file = event.target.files[0];
				if (!file) return;
				const reader = new FileReader();
				reader.onload = (e) => { this.processImportData(e.target.result); };
				reader.readAsText(file);
				event.target.value = '';
			},

			processImportData(data) {
				try {
					const parsed = JSON.parse(data);
					if (parsed.courses && Array.isArray(parsed.courses)) {
						this.courses = parsed.courses;
						this.nextId = parsed.nextId || Math.max(...parsed.courses.map(c => c.id), 0) + 1;
						this.saveToStorage();
						uni.showToast({ title: `✅ 导入成功，共 ${this.courses.length} 门课程`, icon: 'success' });
					} else {
						uni.showToast({ title: '❌ 无效的数据格式', icon: 'none' });
					}
				} catch (e) {
					uni.showToast({ title: '❌ 数据解析失败', icon: 'none' });
				}
			},

			calcListHeight() {
				const systemInfo = uni.getSystemInfoSync();
				const windowHeight = systemInfo.windowHeight || 844;
				this.listHeight = windowHeight - 60 - 44 - 130 - 56 - 150;
				if (this.listHeight < 200) this.listHeight = 400;
			},

			switchView(type) {
				this.currentView = type;
			},
			searchCourses() {},
			
			selectWeekType(type) {
				this.form.weekType = type;
			},
			
			openAddModal() {
				this.isEditMode = false;
				this.editingId = null;
				this.resetForm();
				this.showModal = true;
			},
			
			openEditModal(course) {
				this.isEditMode = true;
				this.editingId = course.id;
				this.form.name = course.name;
				this.form.teacher = course.teacher || '';
				this.form.weekType = course.weekType || 'single';
				this.form.singleTime = course.singleTime || '';
				this.form.singleLocation = course.singleLocation || '';
				this.form.doubleTime = course.doubleTime || '';
				this.form.doubleLocation = course.doubleLocation || '';
				this.form.time = course.time || '';
				this.form.location = course.location || '';
				this.showModal = true;
			},
			
			closeModal() {
				this.showModal = false;
				this.resetForm();
			},
			
			submitCourse() {
				const { name, teacher, weekType, singleTime, singleLocation, doubleTime, doubleLocation, time, location } = this.form;
				if (!name.trim()) {
					uni.showToast({ title: '请填写课程名称', icon: 'none' });
					return;
				}
				
				let courseData = {
					name: name.trim(),
					teacher: teacher.trim() || '未填写',
					weekType: weekType,
					singleTime: singleTime || '',
					singleLocation: singleLocation || '',
					doubleTime: doubleTime || '',
					doubleLocation: doubleLocation || '',
					time: time || '',
					location: location || ''
				};
				
				if (weekType === 'single') {
					if (!courseData.singleTime) courseData.singleTime = time || '';
					if (!courseData.singleLocation) courseData.singleLocation = location || '';
				} else if (weekType === 'double') {
					if (!courseData.doubleTime) courseData.doubleTime = time || '';
					if (!courseData.doubleLocation) courseData.doubleLocation = location || '';
				}

				if (this.isEditMode && this.editingId) {
					const index = this.courses.findIndex(c => c.id === this.editingId);
					if (index !== -1) {
						this.courses[index] = { ...this.courses[index], ...courseData };
						uni.showToast({ title: '✅ 更新成功', icon: 'success' });
					}
				} else {
					this.courses.push({
						id: this.nextId++,
						...courseData
					});
					uni.showToast({ title: '✅ 添加成功', icon: 'success' });
				}
				this.closeModal();
				this.saveToStorage();
			},
			
			deleteCourse(id) {
				uni.showModal({
					title: '确认删除',
					content: '确定要删除该课程吗？',
					success: (res) => {
						if (res.confirm) {
							this.courses = this.courses.filter(c => c.id !== id);
							this.saveToStorage();
							uni.showToast({ title: '已删除', icon: 'success' });
						}
					}
				});
			},
			
			resetForm() {
				this.form = {
					name: '',
					teacher: '',
					weekType: this.currentWeekParity,
					singleTime: '',
					singleLocation: '',
					doubleTime: '',
					doubleLocation: '',
					time: '',
					location: ''
				};
				this.editingId = null;
				this.isEditMode = false;
			}
		},
		onLoad() {
			this.calculateCurrentWeek();
			this.loadFromStorage();
			this.calcListHeight();
		},
		onReady() {
			this.calcListHeight();
		}
	}
</script>

<style>
	/* ===== 全局样式 ===== */
	.container {
		padding: 12px 16px 20px;
		background: #f2f2f7;
		min-height: 100vh;
		position: relative;
		box-sizing: border-box;
	}

	/* ===== 顶部 ===== */
	.header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		margin-bottom: 10px;
		padding-top: 4px;
	}
	.header-left {
		display: flex;
		align-items: baseline;
		gap: 10px;
	}
	.title {
		font-size: 24px;
		font-weight: 700;
		color: #1c1c1e;
	}
	.header-actions {
		display: flex;
		align-items: center;
		gap: 6px;
	}
	.header-btn {
		font-size: 20px;
		padding: 4px 8px;
		border-radius: 20px;
		background: #f2f2f7;
	}
	.header-btn:active {
		opacity: 0.6;
		transform: scale(0.92);
	}
	.week-toggle {
		display: flex;
		background: #e5e5ea;
		border-radius: 28px;
		padding: 2px;
	}
	.toggle-item {
		padding: 6px 16px;
		border-radius: 28px;
		font-size: 15px;
		font-weight: 600;
		color: #3a3a3c;
		transition: all 0.2s;
	}
	.toggle-item.active {
		background: #ffffff;
		color: #007aff;
		box-shadow: 0 2px 8px rgba(0, 122, 255, 0.2);
	}

	/* ===== 搜索栏 ===== */
	.search-bar {
		display: flex;
		align-items: center;
		background: #ffffff;
		border-radius: 28px;
		padding: 3px 3px 3px 16px;
		margin-bottom: 12px;
		border: 1px solid #e5e5ea;
		height: 44px;
	}
	.search-input {
		flex: 1;
		height: 38px;
		font-size: 16px;
		color: #1c1c1e;
	}
	.search-btn {
		background: #007aff;
		color: #fff;
		padding: 6px 18px;
		border-radius: 28px;
		font-weight: 600;
		font-size: 14px;
		height: 38px;
		line-height: 38px;
		text-align: center;
	}

	/* ===== 周次卡片 ===== */
	.week-hero {
		background: #ffffff;
		border-radius: 18px;
		padding: 16px 20px;
		margin-bottom: 14px;
		border: 1px solid #e9edf2;
		box-shadow: 0 2px 10px rgba(0, 0, 0, 0.04);
	}
	.week-hero-content {
		display: flex;
		flex-direction: column;
		gap: 8px;
	}
	.week-number-display {
		display: flex;
		align-items: center;
		gap: 12px;
	}
	.week-number-big {
		font-size: 24px;
		font-weight: 700;
		color: #1c1c1e;
	}
	.week-parity-badge {
		display: inline-flex;
		align-items: center;
		gap: 4px;
		padding: 2px 14px 2px 10px;
		border-radius: 30px;
		font-weight: 600;
		font-size: 14px;
	}
	.parity-single {
		background: #e9f0ff;
		color: #007aff;
	}
	.parity-double {
		background: #f0e9ff;
		color: #8b5cf6;
	}
	.parity-icon {
		font-size: 15px;
	}
	.parity-text {
		font-size: 14px;
	}
	.week-date-range {
		display: flex;
		align-items: center;
		gap: 6px;
	}
	.date-icon {
		font-size: 14px;
	}
	.date-text {
		font-size: 14px;
		color: #8e8e93;
		font-weight: 400;
	}

	/* ===== 进度条区域 ===== */
	.progress-section {
		margin-top: 4px;
		display: flex;
		flex-direction: column;
		gap: 6px;
	}
	.progress-item {
		display: flex;
		flex-direction: column;
		gap: 3px;
	}
	.progress-label {
		display: flex;
		justify-content: space-between;
		font-size: 13px;
		color: #3a3a3c;
	}
	.progress-label-text {
		font-weight: 400;
	}
	.progress-label-value {
		font-weight: 600;
		color: #1c1c1e;
	}
	.progress-bar {
		width: 100%;
		height: 4px;
		background: #e9edf2;
		border-radius: 10px;
		overflow: hidden;
	}
	.progress-fill {
		height: 100%;
		border-radius: 10px;
		background: #007aff;
		transition: width 0.5s ease;
	}
	.semester-fill {
		background: #8b5cf6;
	}

	/* ===== 课程列表 ===== */
	.course-list {
		flex: 1;
		margin-bottom: 12px;
	}
	.empty-state {
		text-align: center;
		padding: 40px 20px;
		color: #8e8e93;
		background: #ffffffcc;
		border-radius: 32px;
		border: 1px dashed #d1d1d6;
	}
	.sub-text {
		display: block;
		font-size: 13px;
		margin-top: 6px;
	}

	/* ===== 课程卡片 ===== */
	.course-card {
		background: #ffffff;
		border-radius: 20px;
		padding: 14px 16px;
		margin-bottom: 12px;
		border: 1px solid #f0f0f3;
		box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
	}
	.card-header {
		display: flex;
		justify-content: space-between;
		align-items: baseline;
		margin-bottom: 6px;
	}
	.course-name {
		font-size: 18px;
		font-weight: 700;
		color: #1c1c1e;
	}
	.week-badge {
		padding: 3px 12px;
		border-radius: 32px;
		font-size: 12px;
		font-weight: 600;
	}
	.badge-single {
		background: #e9f0ff;
		color: #007aff;
	}
	.badge-double {
		background: #f0e9ff;
		color: #8b5cf6;
	}
	.badge-both {
		background: #e6f7e6;
		color: #22a65e;
	}
	.card-body {
		display: flex;
		flex-wrap: wrap;
		gap: 5px 10px;
		margin-bottom: 4px;
	}
	.info-item {
		display: flex;
		align-items: center;
		gap: 3px;
		background: #f8f8fc;
		padding: 3px 12px 3px 8px;
		border-radius: 24px;
		font-size: 13px;
		border: 0.5px solid #efeff3;
	}
	.label {
		color: #8e8e93;
	}
	.value {
		color: #1c1c1e;
		font-weight: 500;
	}
	.card-detail {
		background: #f8f8fc;
		border-radius: 12px;
		padding: 6px 12px;
		margin: 4px 0 8px 0;
	}
	.detail-row {
		display: flex;
		align-items: center;
		gap: 8px;
		font-size: 13px;
		padding: 2px 0;
	}
	.detail-label {
		font-weight: 600;
		color: #3a3a3c;
		min-width: 44px;
	}
	.detail-value {
		color: #1c1c1e;
	}
	.card-footer {
		display: flex;
		justify-content: flex-end;
		border-top: 1px solid #f0f0f3;
		padding-top: 10px;
	}
	.card-actions {
		display: flex;
		gap: 10px;
	}
	.action-btn {
		padding: 4px 16px;
		border-radius: 24px;
		font-size: 14px;
		font-weight: 500;
		background: #f2f2f7;
		color: #007aff;
	}
	.delete-btn {
		color: #ff3b30;
		background: #fce8e6;
	}

	/* ===== 浮动添加按钮 ===== */
	.fab {
		position: fixed;
		bottom: 36px;
		right: 20px;
		width: 58px;
		height: 58px;
		background: #007aff;
		border-radius: 50%;
		display: flex;
		align-items: center;
		justify-content: center;
		box-shadow: 0 4px 16px rgba(0, 122, 255, 0.35);
		z-index: 100;
	}
	.fab:active {
		transform: scale(0.92);
	}
	.fab-icon {
		font-size: 34px;
		color: #fff;
		font-weight: 300;
		line-height: 1;
	}

	/* ===== 弹窗 ===== */
	.modal-mask {
		position: fixed;
		top: 0;
		left: 0;
		right: 0;
		bottom: 0;
		background: rgba(0, 0, 0, 0.45);
		display: flex;
		align-items: center;
		justify-content: center;
		z-index: 999;
		animation: fadeIn 0.25s ease;
	}
	@keyframes fadeIn {
		from { opacity: 0; }
		to { opacity: 1; }
	}
	.modal-content {
		width: 92%;
		max-width: 370px;
		max-height: 90vh;
		background: #ffffff;
		border-radius: 28px;
		overflow: hidden;
		animation: slideUp 0.3s ease;
	}
	@keyframes slideUp {
		from { transform: translateY(30px); opacity: 0; }
		to { transform: translateY(0); opacity: 1; }
	}
	.modal-header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		padding: 16px 20px 12px 20px;
		border-bottom: 1px solid #f0f0f3;
	}
	.modal-title {
		font-size: 18px;
		font-weight: 700;
		color: #1c1c1e;
	}
	.modal-close {
		font-size: 22px;
		color: #8e8e93;
		padding: 2px 6px;
	}
	.modal-close:active {
		opacity: 0.5;
	}
	.modal-body {
		padding: 14px 20px 8px 20px;
		max-height: 60vh;
		overflow-y: auto;
	}
	.modal-field {
		margin-bottom: 14px;
	}
	.field-label {
		display: block;
		font-size: 14px;
		font-weight: 600;
		color: #3a3a3c;
		margin-bottom: 5px;
	}
	.required {
		color: #ff3b30;
	}
	.field-input {
		width: 100%;
		height: 42px;
		padding: 0 14px;
		border-radius: 32px;
		border: 1px solid #d9d9de;
		background: #fafafc;
		font-size: 15px;
		color: #1c1c1e;
	}
	.field-input.half {
		width: calc(50% - 5px);
		display: inline-block;
	}
	.detail-row-input {
		display: flex;
		gap: 10px;
	}
	.hint-text {
		font-size: 12px;
		color: #8e8e93;
		margin-top: 4px;
		display: block;
	}
	.week-detail-field {
		background: #f8f8fc;
		border-radius: 16px;
		padding: 12px 14px;
		margin-bottom: 14px;
	}
	
	.week-type-selector {
		display: flex;
		gap: 8px;
		flex-wrap: wrap;
	}
	.week-type-option {
		flex: 1;
		min-width: 80px;
		padding: 10px 12px;
		border-radius: 14px;
		border: 2px solid #e5e5ea;
		background: #fafafc;
		text-align: center;
		transition: all 0.2s;
	}
	.week-type-option:active {
		transform: scale(0.96);
	}
	.week-type-option.active {
		border-color: #007aff;
		background: #e9f0ff;
	}
	.week-type-option text:first-child {
		font-size: 15px;
		font-weight: 600;
		display: block;
	}
	.week-type-desc {
		font-size: 11px;
		color: #8e8e93;
	}
	
	.modal-hint {
		background: #f0f4ff;
		border-radius: 12px;
		padding: 10px 14px;
		margin: 4px 0 8px 0;
		font-size: 13px;
		color: #3a3a3c;
	}
	
	.modal-footer {
		display: flex;
		gap: 10px;
		padding: 12px 20px 18px 20px;
		border-top: 1px solid #f0f0f3;
	}
	.modal-btn {
		flex: 1;
		height: 44px;
		border-radius: 32px;
		display: flex;
		align-items: center;
		justify-content: center;
		font-size: 16px;
		font-weight: 600;
	}
	.cancel-btn {
		background: #f2f2f7;
		color: #3a3a3c;
	}
	.confirm-btn {
		background: #007aff;
		color: #ffffff;
	}
	.modal-btn:active {
		opacity: 0.6;
		transform: scale(0.97);
	}
</style>
<template>
  <div class="phone-showcase">
    <div class="canvas-container" ref="canvasContainer">
      <canvas ref="canvasElement"></canvas>
    </div>
    
    <!-- 控制界面 -->
    <div class="controls" v-if="showControls">
      <div class="control-panel">
        <h3>手机配置</h3>
        
        <div class="control-section">
          <label>颜色</label>
          <div class="color-options">
            <button 
              v-for="color in colors" 
              :key="color.value"
              :class="['color-btn', { active: currentColor === color.value }]"
              :style="{ backgroundColor: color.hex }"
              @click="changeColor(color.value)"
            >
              <span class="color-name">{{ color.name }}</span>
            </button>
          </div>
        </div>
        
        <div class="control-section">
          <label>材质</label>
          <div class="material-options">
            <button 
              v-for="material in materials" 
              :key="material.value"
              :class="['material-btn', { active: currentMaterial === material.value }]"
              @click="changeMaterial(material.value)"
            >
              <span class="material-icon">{{ material.icon }}</span>
              <span class="material-name">{{ material.name }}</span>
            </button>
          </div>
        </div>
        
        <button class="close-btn" @click="closeControls">关闭</button>
      </div>
    </div>
    
    <!-- 热点标记 -->
    <div 
      v-for="hotspot in hotspots"
      :key="hotspot.id"
      :class="['hotspot', { visible: showHotspots }]"
      :style="getHotspotStyle(hotspot.position)"
      @click="handleHotspotClick(hotspot)"
    >
      <div class="hotspot-pulse"></div>
      <div class="hotspot-dot"></div>
      <div class="hotspot-label">{{ hotspot.label }}</div>
    </div>
    
    <!-- 提示信息 -->
    <div class="info-overlay">
      <h1>Phone X Pro</h1>
      <p>拖拽旋转 · 滚轮缩放 · 点击热点配置</p>
    </div>
    
    <!-- 重置视角按钮 -->
    <button class="reset-view-btn" @click="resetView">
      <span class="reset-icon">⟲</span>
      <span class="reset-text">重置视角</span>
    </button>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, computed, nextTick } from 'vue'
import * as THREE from 'three'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'

const canvasContainer = ref(null)
const canvasElement = ref(null)

const showControls = ref(false)
const showHotspots = ref(true)

const currentColor = ref('black')
const currentMaterial = ref('glass')

const colors = [
  { value: 'black', name: '黑色', hex: '#1a1a1a' },
  { value: 'white', name: '白色', hex: '#f5f5f5' },
  { value: 'blue', name: '蓝色', hex: '#1e88e5' }
]

const materials = [
  { value: 'glass', name: '玻璃', icon: '💎' },
  { value: 'matte', name: '磨砂', icon: '🌫️' },
  { value: 'metal', name: '金属', icon: '⚡' }
]

const hotspots = [
  { id: 1, position: new THREE.Vector3(0, 1.2, 0.5), label: '配置', type: 'config' },
  { id: 2, position: new THREE.Vector3(0, -1.2, 0.5), label: '详情', type: 'details' }
]

let scene, camera, renderer, controls
let phoneGroup
let phoneMaterials = {}
let raycaster, mouse

const colorMap = {
  black: new THREE.Color(0x1a1a1a),
  white: new THREE.Color(0xf5f5f5),
  blue: new THREE.Color(0x1e88e5)
}

function initScene() {
  scene = new THREE.Scene()
  
  // 相机
  camera = new THREE.PerspectiveCamera(
    45,
    canvasContainer.value.clientWidth / canvasContainer.value.clientHeight,
    0.1,
    1000
  )
  camera.position.set(0, 0, 5)
  
  // 渲染器
  renderer = new THREE.WebGLRenderer({
    canvas: canvasElement.value,
    antialias: true,
    alpha: true
  })
  renderer.setSize(
    canvasContainer.value.clientWidth,
    canvasContainer.value.clientHeight
  )
  renderer.setPixelRatio(window.devicePixelRatio)
  renderer.shadowMap.enabled = true
  renderer.shadowMap.type = THREE.PCFSoftShadowMap
  renderer.outputColorSpace = THREE.SRGBColorSpace
  renderer.toneMapping = THREE.ACESFilmicToneMapping
  renderer.toneMappingExposure = 1.0
  
  // 控制器
  controls = new OrbitControls(camera, renderer.domElement)
  controls.enableDamping = true
  controls.dampingFactor = 0.05
  controls.minDistance = 3
  controls.maxDistance = 10
  controls.maxPolarAngle = Math.PI / 1.5
  controls.autoRotate = true
  controls.autoRotateSpeed = 0.5
  
  // 保存初始状态
  controls.saveState()
  
  // 光线
  const ambientLight = new THREE.AmbientLight(0xffffff, 0.6)
  scene.add(ambientLight)
  
  const directionalLight = new THREE.DirectionalLight(0xffffff, 1)
  directionalLight.position.set(5, 5, 5)
  directionalLight.castShadow = true
  directionalLight.shadow.mapSize.width = 2048
  directionalLight.shadow.mapSize.height = 2048
  scene.add(directionalLight)
  
  const fillLight = new THREE.DirectionalLight(0xffffff, 0.5)
  fillLight.position.set(-5, 0, -5)
  scene.add(fillLight)
  
  const rimLight = new THREE.DirectionalLight(0x88ccff, 0.3)
  rimLight.position.set(0, 5, -5)
  scene.add(rimLight)
  
  // 射线投射器
  raycaster = new THREE.Raycaster()
  mouse = new THREE.Vector2()
  
  // 创建手机模型
  createPhoneModel()
  
  // 事件监听
  window.addEventListener('resize', onWindowResize)
  renderer.domElement.addEventListener('click', onMouseClick)
  renderer.domElement.addEventListener('mousemove', onMouseMove)
}

function createPhoneModel() {
  phoneGroup = new THREE.Group()
  
  // 手机主体尺寸
  const phoneWidth = 1.5
  const phoneHeight = 3
  const phoneDepth = 0.15
  const cornerRadius = 0.12
  
  // 手机后盖
  const backGeometry = new THREE.BoxGeometry(phoneWidth, phoneHeight, phoneDepth)
  const backMaterial = createPhoneMaterial('black', 'glass')
  const backMesh = new THREE.Mesh(backGeometry, backMaterial)
  backMesh.castShadow = true
  backMesh.receiveShadow = true
  phoneGroup.add(backMesh)
  phoneMaterials.back = backMesh
  
  // 屏幕
  const screenGeometry = new THREE.BoxGeometry(phoneWidth - 0.05, phoneHeight - 0.1, 0.01)
  const screenMaterial = new THREE.MeshPhysicalMaterial({
    color: 0x0a0a0a,
    metalness: 0.9,
    roughness: 0.1,
    transparent: true,
    opacity: 0.95
  })
  const screenMesh = new THREE.Mesh(screenGeometry, screenMaterial)
  screenMesh.position.z = phoneDepth / 2 + 0.005
  phoneGroup.add(screenMesh)
  phoneMaterials.screen = screenMesh
  
  // 摄像头模组
  const cameraGroup = new THREE.Group()
  
  // 摄像头模组底座
  const cameraBaseGeometry = new THREE.BoxGeometry(0.5, 0.5, 0.05)
  const cameraBaseMaterial = new THREE.MeshPhysicalMaterial({
    color: 0x2a2a2a,
    metalness: 0.8,
    roughness: 0.2
  })
  const cameraBase = new THREE.Mesh(cameraBaseGeometry, cameraBaseMaterial)
  cameraBase.position.set(-0.35, 1.0, phoneDepth / 2 + 0.025)
  cameraGroup.add(cameraBase)
  
  // 摄像头镜头
  for (let i = 0; i < 3; i++) {
    const lensGeometry = new THREE.CylinderGeometry(0.06, 0.06, 0.02, 32)
    const lensMaterial = new THREE.MeshPhysicalMaterial({
      color: 0x111111,
      metalness: 0.1,
      roughness: 0.1,
      clearcoat: 1,
      clearcoatRoughness: 0.1
    })
    const lens = new THREE.Mesh(lensGeometry, lensMaterial)
    lens.rotation.x = Math.PI / 2
    lens.position.set(
      -0.35 + (i % 2) * 0.2,
      1.0 + Math.floor(i / 2) * 0.2,
      phoneDepth / 2 + 0.05
    )
    cameraGroup.add(lens)
  }
  
  phoneGroup.add(cameraGroup)
  phoneMaterials.camera = cameraGroup
  
  // 边框
  const frameGeometry = new THREE.BoxGeometry(phoneWidth + 0.02, phoneHeight + 0.02, phoneDepth + 0.02)
  const frameMaterial = new THREE.MeshPhysicalMaterial({
    color: 0x333333,
    metalness: 0.9,
    roughness: 0.3
  })
  const frameMesh = new THREE.Mesh(frameGeometry, frameMaterial)
  phoneGroup.add(frameMesh)
  phoneMaterials.frame = frameMesh
  
  // 将手机放在中间
  phoneGroup.position.z = -0
  scene.add(phoneGroup)
}

function createPhoneMaterial(color, materialType) {
  const baseColor = colorMap[color]
  
  switch (materialType) {
    case 'glass':
      return new THREE.MeshPhysicalMaterial({
        color: baseColor,
        metalness: 0.1,
        roughness: 0.05,
        clearcoat: 1,
        clearcoatRoughness: 0.05,
        transmission: 0.1,
        reflectivity: 0.9
      })
    case 'matte':
      return new THREE.MeshStandardMaterial({
        color: baseColor,
        metalness: 0.1,
        roughness: 0.8
      })
    case 'metal':
      return new THREE.MeshStandardMaterial({
        color: baseColor,
        metalness: 0.9,
        roughness: 0.2
      })
    default:
      return new THREE.MeshStandardMaterial({
        color: baseColor,
        metalness: 0.5,
        roughness: 0.5
      })
  }
}

function updatePhoneMaterials() {
  if (!phoneMaterials.back) return
  
  const newMaterial = createPhoneMaterial(currentColor.value, currentMaterial.value)
  
  // 保存旧材质的属性以便平滑过渡
  const oldMaterial = phoneMaterials.back.material
  
  // 使用TWEEN或者直接替换（简化版，实际项目中可以使用TWEEN.js实现平滑过渡）
  phoneMaterials.back.material = newMaterial
  
  // 更新边框颜色以匹配
  if (phoneMaterials.frame) {
    const frameColor = currentColor.value === 'white' ? 0xaaaaaa : 0x333333
    phoneMaterials.frame.material.color.setHex(frameColor)
  }
}

function getHotspotStyle(position) {
  if (!camera || !renderer) return { display: 'none' }
  
  // 将3D坐标转换为屏幕坐标
  const vector = position.clone()
  vector.project(camera)
  
  // 检查热点是否在相机视野内（z < 1 表示在相机前方）
  // 在透视投影中，z 值范围：-1（远裁剪面）到 1（近裁剪面）
  // z > 1 表示在相机近裁剪面之前（相机后面）
  if (vector.z > 1) {
    return { display: 'none' }
  }
  
  const x = (vector.x * 0.5 + 0.5) * renderer.domElement.clientWidth
  const y = -(vector.y * 0.5 - 0.5) * renderer.domElement.clientHeight
  
  // 检查坐标是否在屏幕范围内
  const isInScreen = 
    x >= -50 && x <= renderer.domElement.clientWidth + 50 &&
    y >= -50 && y <= renderer.domElement.clientHeight + 50
  
  if (!isInScreen) {
    return { display: 'none' }
  }
  
  return {
    left: `${x}px`,
    top: `${y}px`
  }
}

function handleHotspotClick(hotspot) {
  if (hotspot.type === 'config') {
    showControls.value = true
    controls.autoRotate = false
  }
}

function changeColor(color) {
  currentColor.value = color
  updatePhoneMaterials()
}

function changeMaterial(material) {
  currentMaterial.value = material
  updatePhoneMaterials()
}

function closeControls() {
  showControls.value = false
  controls.autoRotate = true
}

function resetView() {
  if (!controls) return
  
  // 恢复到保存的初始状态
  controls.reset()
  
  // 重新启用自动旋转
  controls.autoRotate = true
}

function onWindowResize() {
  if (!camera || !renderer) return
  
  camera.aspect = canvasContainer.value.clientWidth / canvasContainer.value.clientHeight
  camera.updateProjectionMatrix()
  renderer.setSize(
    canvasContainer.value.clientWidth,
    canvasContainer.value.clientHeight
  )
}

function onMouseClick(event) {
  if (!renderer || !camera) return
  
  const rect = renderer.domElement.getBoundingClientRect()
  mouse.x = ((event.clientX - rect.left) / rect.width) * 2 - 1
  mouse.y = -((event.clientY - rect.top) / rect.height) * 2 + 1
  
  raycaster.setFromCamera(mouse, camera)
  const intersects = raycaster.intersectObjects([phoneMaterials.back])
  
  if (intersects.length > 0) {
    // 点击到手机模型，这里可以添加交互
  }
}

function onMouseMove(event) {
  if (!renderer || !camera) return
  
  const rect = renderer.domElement.getBoundingClientRect()
  mouse.x = ((event.clientX - rect.left) / rect.width) * 2 - 1
  mouse.y = -((event.clientY - rect.top) / rect.height) * 2 + 1
  
  raycaster.setFromCamera(mouse, camera)
  const intersects = raycaster.intersectObjects([phoneMaterials.back])
  
  // 可以在这里添加悬停效果
}

function animate() {
  requestAnimationFrame(animate)
  controls.update()
  renderer.render(scene, camera)
}

onMounted(() => {
  nextTick(() => {
    initScene()
    animate()
  })
})

onUnmounted(() => {
  window.removeEventListener('resize', onWindowResize)
  if (renderer) {
    renderer.domElement.removeEventListener('click', onMouseClick)
    renderer.domElement.removeEventListener('mousemove', onMouseMove)
    renderer.dispose()
  }
})
</script>

<style scoped>
.phone-showcase {
  width: 100%;
  height: 100%;
  position: relative;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 50%, #f093fb 100%);
  overflow: hidden;
}

.canvas-container {
  width: 100%;
  height: 100%;
  position: relative;
}

canvas {
  display: block;
  width: 100%;
  height: 100%;
}

/* 控制界面 */
.controls {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.7);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 100;
  backdrop-filter: blur(5px);
  animation: fadeIn 0.3s ease;
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

.control-panel {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 20px;
  padding: 40px;
  max-width: 500px;
  width: 90%;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  animation: slideUp 0.4s ease;
}

@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.control-panel h3 {
  text-align: center;
  margin-bottom: 30px;
  font-size: 24px;
  color: #333;
  font-weight: 600;
}

.control-section {
  margin-bottom: 30px;
}

.control-section label {
  display: block;
  margin-bottom: 15px;
  font-size: 16px;
  color: #666;
  font-weight: 500;
}

.color-options {
  display: flex;
  gap: 15px;
  justify-content: center;
}

.color-btn {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  border: 3px solid transparent;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
}

.color-btn:hover {
  transform: scale(1.1);
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.3);
}

.color-btn.active {
  border-color: #667eea;
  transform: scale(1.15);
}

.color-name {
  position: absolute;
  bottom: -25px;
  font-size: 12px;
  color: #666;
  white-space: nowrap;
}

.material-options {
  display: flex;
  gap: 15px;
  justify-content: center;
}

.material-btn {
  padding: 20px 30px;
  border: 2px solid #e0e0e0;
  border-radius: 15px;
  background: white;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
}

.material-btn:hover {
  border-color: #667eea;
  background: #f8f9ff;
  transform: translateY(-3px);
  box-shadow: 0 5px 15px rgba(102, 126, 234, 0.2);
}

.material-btn.active {
  border-color: #667eea;
  background: #f0f3ff;
  box-shadow: 0 5px 20px rgba(102, 126, 234, 0.3);
}

.material-icon {
  font-size: 24px;
}

.material-name {
  font-size: 14px;
  color: #333;
  font-weight: 500;
}

.close-btn {
  width: 100%;
  padding: 15px;
  border: none;
  border-radius: 10px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  margin-top: 10px;
}

.close-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 20px rgba(102, 126, 234, 0.4);
}

/* 热点样式 */
.hotspot {
  position: absolute;
  transform: translate(-50%, -50%);
  cursor: pointer;
  transition: all 0.3s ease;
  z-index: 50;
  visibility: hidden;
  opacity: 0;
  pointer-events: none;
}

.hotspot.visible {
  visibility: visible;
  opacity: 1;
  pointer-events: auto;
}

.hotspot-pulse {
  position: absolute;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background: rgba(102, 126, 234, 0.3);
  animation: pulse 2s infinite;
  transform: translate(-50%, -50%);
  top: 50%;
  left: 50%;
}

@keyframes pulse {
  0% {
    transform: translate(-50%, -50%) scale(1);
    opacity: 1;
  }
  100% {
    transform: translate(-50%, -50%) scale(2);
    opacity: 0;
  }
}

.hotspot-dot {
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border: 3px solid white;
  box-shadow: 0 2px 10px rgba(102, 126, 234, 0.5);
  transition: all 0.3s ease;
}

.hotspot:hover .hotspot-dot {
  transform: scale(1.3);
  box-shadow: 0 4px 20px rgba(102, 126, 234, 0.7);
}

.hotspot-label {
  position: absolute;
  top: 50%;
  left: 30px;
  transform: translateY(-50%);
  background: rgba(255, 255, 255, 0.95);
  padding: 8px 16px;
  border-radius: 20px;
  font-size: 14px;
  font-weight: 600;
  color: #333;
  white-space: nowrap;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
  opacity: 0;
  transition: all 0.3s ease;
  pointer-events: none;
}

.hotspot:hover .hotspot-label {
  opacity: 1;
  left: 35px;
}

/* 信息覆盖层 */
.info-overlay {
  position: absolute;
  bottom: 40px;
  left: 50%;
  transform: translateX(-50%);
  text-align: center;
  color: white;
  z-index: 10;
  pointer-events: none;
}

.info-overlay h1 {
  font-size: 32px;
  font-weight: 700;
  margin-bottom: 10px;
  text-shadow: 0 2px 10px rgba(0, 0, 0, 0.3);
  letter-spacing: 2px;
}

.info-overlay p {
  font-size: 14px;
  opacity: 0.9;
  text-shadow: 0 1px 5px rgba(0, 0, 0, 0.3);
  letter-spacing: 1px;
}

/* 重置视角按钮 */
.reset-view-btn {
  position: absolute;
  top: 30px;
  right: 30px;
  z-index: 50;
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 12px 20px;
  background: rgba(255, 255, 255, 0.95);
  border: none;
  border-radius: 30px;
  cursor: pointer;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
  transition: all 0.3s ease;
}

.reset-view-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 25px rgba(0, 0, 0, 0.2);
  background: white;
}

.reset-view-btn:active {
  transform: translateY(0);
}

.reset-icon {
  font-size: 18px;
  transition: transform 0.5s ease;
}

.reset-view-btn:hover .reset-icon {
  transform: rotate(180deg);
}

.reset-text {
  font-size: 14px;
  font-weight: 600;
  color: #333;
  letter-spacing: 0.5px;
}

/* 重置按钮点击动画 */
.reset-view-btn:active .reset-icon {
  transform: rotate(360deg);
  transition: transform 0.3s ease;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .control-panel {
    padding: 30px 20px;
  }
  
  .control-panel h3 {
    font-size: 20px;
  }
  
  .color-btn {
    width: 50px;
    height: 50px;
  }
  
  .material-btn {
    padding: 15px 20px;
  }
  
  .info-overlay h1 {
    font-size: 24px;
  }
  
  .info-overlay p {
    font-size: 12px;
  }
  
  .reset-view-btn {
    top: 20px;
    right: 20px;
    padding: 10px 15px;
  }
  
  .reset-text {
    display: none;
  }
  
  .reset-icon {
    font-size: 20px;
  }
}
</style>

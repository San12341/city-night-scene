<script setup lang="ts">
import * as THREE from 'three';
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js';
import { onMounted, onUnmounted, ref } from 'vue';

// 场景相关变量
let scene: THREE.Scene;
let camera: THREE.PerspectiveCamera;
let renderer: THREE.WebGLRenderer;
let controls: OrbitControls;
let clock: THREE.Clock;

// 城市元素变量
let buildings: THREE.Mesh[] = [];
let vehicles: THREE.Mesh[] = [];
let vehiclePaths: THREE.CatmullRomCurve3[] = [];
let vehicleTimes: number[] = [];

// DOM元素引用
const container = ref<HTMLElement | null>(null);

// 初始化场景
function initScene() {
  // 创建场景
  scene = new THREE.Scene();
  scene.background = new THREE.Color(0x0a0a1a); // 深色背景模拟夜晚
  
  // 创建相机
  camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
  camera.position.set(20, 10, 20); // 设置初始视角
  
  // 创建渲染器
  renderer = new THREE.WebGLRenderer({ antialias: true });
  renderer.setSize(window.innerWidth, window.innerHeight);
  renderer.shadowMap.enabled = true;
  renderer.shadowMap.type = THREE.PCFSoftShadowMap;
  
  // 添加到DOM
  if (container.value) {
    container.value.appendChild(renderer.domElement);
  }
  
  // 创建时钟
  clock = new THREE.Clock();
  
  // 初始化控制器
  initControls();
  
  // 添加光源
  addLights();
  
  // 创建城市元素
  createCity();
  
  // 窗口大小变化监听
  window.addEventListener('resize', onWindowResize);
}

// 初始化控制器
function initControls() {
  controls = new OrbitControls(camera, renderer.domElement);
  
  // 设置控制限制
  controls.enableDamping = true;
  controls.dampingFactor = 0.05;
  controls.maxPolarAngle = Math.PI * 0.7; // 限制最大俯仰角
  controls.minPolarAngle = Math.PI * 0.2; // 限制最小俯仰角
  controls.enableZoom = true;
  controls.enableRotate = true;
  controls.enablePan = true;
  
  // 预设视角
  const presetViews = [
    { name: '高空俯瞰', position: new THREE.Vector3(0, 50, 0), target: new THREE.Vector3(0, 0, 0) },
    { name: '街道视角', position: new THREE.Vector3(10, 2, 10), target: new THREE.Vector3(0, 0, 0) }
  ];
  
  // 添加预设视角切换按钮
  createViewButtons(presetViews);
}

// 创建视角切换按钮
function createViewButtons(views: { name: string; position: THREE.Vector3; target: THREE.Vector3 }[]) {
  const buttonContainer = document.createElement('div');
  buttonContainer.style.position = 'absolute';
  buttonContainer.style.top = '20px';
  buttonContainer.style.left = '20px';
  buttonContainer.style.zIndex = '100';
  
  views.forEach(view => {
    const button = document.createElement('button');
    button.textContent = view.name;
    button.style.padding = '8px 12px';
    button.style.marginRight = '8px';
    button.style.backgroundColor = '#0a0a1a';
    button.style.color = '#fff';
    button.style.border = '1px solid #333';
    button.style.borderRadius = '4px';
    button.style.cursor = 'pointer';
    
    button.addEventListener('click', () => {
      // 平滑切换视角
      const duration = 1000; // 切换时间（毫秒）
      const startPosition = camera.position.clone();
      const startTarget = controls.target.clone();
      const startTime = performance.now();
      
      function animate() {
        const elapsed = performance.now() - startTime;
        const t = Math.min(elapsed / duration, 1);
        
        // 使用缓动函数
        const easeT = t * t * (3 - 2 * t);
        
        // 插值位置和目标
        camera.position.lerpVectors(startPosition, view.position, easeT);
        controls.target.lerpVectors(startTarget, view.target, easeT);
        
        controls.update();
        
        if (t < 1) {
          requestAnimationFrame(animate);
        }
      }
      
      animate();
    });
    
    buttonContainer.appendChild(button);
  });
  
  document.body.appendChild(buttonContainer);
}

// 添加光源
function addLights() {
  // 环境光
  const ambientLight = new THREE.AmbientLight(0x222233, 0.6);
  scene.add(ambientLight);
  
  // 方向光（模拟月光）
  const directionalLight = new THREE.DirectionalLight(0xffffff, 0.8);
  directionalLight.position.set(50, 50, 50);
  directionalLight.castShadow = true;
  scene.add(directionalLight);
  
  // 调整阴影映射属性
  directionalLight.shadow.mapSize.width = 1024;
  directionalLight.shadow.mapSize.height = 1024;
  directionalLight.shadow.camera.near = 0.5;
  directionalLight.shadow.camera.far = 100;
  directionalLight.shadow.camera.left = -50;
  directionalLight.shadow.camera.right = 50;
  directionalLight.shadow.camera.top = 50;
  directionalLight.shadow.camera.bottom = -50;
}

// 创建城市元素
function createCity() {
  // 创建道路系统
  createRoads();
  
  // 创建建筑物
  createBuildings();
  
  // 创建植被
  createVegetation();
  
  // 创建车辆
  createVehicles();
}

// 创建道路系统
function createRoads() {
  // 道路材质
  const roadMaterial = new THREE.MeshLambertMaterial({ color: 0x333333 });
  const lineMaterial = new THREE.LineBasicMaterial({ color: 0xffffff });
  
  // 创建十字道路
  // 主路（东西向）
  const roadGeometry1 = new THREE.BoxGeometry(40, 0.1, 10);
  const road1 = new THREE.Mesh(roadGeometry1, roadMaterial);
  road1.position.y = 0;
  road1.receiveShadow = true;
  scene.add(road1);
  
  // 辅路（南北向）
  const roadGeometry2 = new THREE.BoxGeometry(10, 0.1, 40);
  const road2 = new THREE.Mesh(roadGeometry2, roadMaterial);
  road2.position.y = 0;
  road2.receiveShadow = true;
  scene.add(road2);
  
  // 添加车道线
  // 东西向道路车道线
  for (let i = -15; i <= 15; i += 6) {
    const lineGeometry = new THREE.BufferGeometry().setFromPoints([
      new THREE.Vector3(-20, 0.11, i),
      new THREE.Vector3(20, 0.11, i)
    ]);
    const line = new THREE.Line(lineGeometry, lineMaterial);
    scene.add(line);
  }
  
  // 南北向道路车道线
  for (let i = -15; i <= 15; i += 6) {
    const lineGeometry = new THREE.BufferGeometry().setFromPoints([
      new THREE.Vector3(i, 0.11, -20),
      new THREE.Vector3(i, 0.11, 20)
    ]);
    const line = new THREE.Line(lineGeometry, lineMaterial);
    scene.add(line);
  }
}

// 创建建筑物
function createBuildings() {
  // 建筑物材质
  const buildingMaterial = new THREE.MeshLambertMaterial({ color: 0x1a1a2e });
  
  // 窗户材质
  const windowMaterial = new THREE.MeshLambertMaterial({ 
    color: 0x4cc9f0,
    emissive: 0x4cc9f0,
    emissiveIntensity: 0.8
  });
  
  // 建筑位置网格
  const gridSize = 10;
  const buildingSpacing = 5;
  
  for (let x = -gridSize; x <= gridSize; x += buildingSpacing) {
    for (let z = -gridSize; z <= gridSize; z += buildingSpacing) {
      // 跳过道路区域
      if (Math.abs(x) < 6 && Math.abs(z) < 6) continue;
      
      // 随机建筑高度
      const height = Math.floor(Math.random() * 10) + 3;
      
      // 创建建筑主体
      const buildingGeometry = new THREE.BoxGeometry(3, height, 3);
      const building = new THREE.Mesh(buildingGeometry, buildingMaterial);
      building.position.set(x, height / 2, z);
      building.castShadow = true;
      building.receiveShadow = true;
      scene.add(building);
      buildings.push(building);
      
      // 添加窗户
      const windowCount = Math.floor(height / 2);
      for (let y = 1; y <= windowCount; y++) {
        // 四面墙都添加窗户
        for (let face = 0; face < 4; face++) {
          // 随机决定窗户是否亮着
          if (Math.random() > 0.5) continue;
          
          const windowGeometry = new THREE.BoxGeometry(0.8, 0.8, 0.1);
          const windowMesh = new THREE.Mesh(windowGeometry, windowMaterial);
          
          // 根据面的方向设置窗户位置
          switch (face) {
            case 0: // 前面
              windowMesh.position.set(x, y * 2, z + 1.55);
              break;
            case 1: // 后面
              windowMesh.position.set(x, y * 2, z - 1.55);
              break;
            case 2: // 左面
              windowMesh.position.set(x - 1.55, y * 2, z);
              break;
            case 3: // 右面
              windowMesh.position.set(x + 1.55, y * 2, z);
              break;
          }
          
          scene.add(windowMesh);
        }
      }
    }
  }
}

// 创建植被
function createVegetation() {
  // 草地材质
  const grassMaterial = new THREE.MeshLambertMaterial({ color: 0x0f380f });
  
  // 创建道路两侧的草地
  // 东西向道路两侧
  const grassGeometry1 = new THREE.BoxGeometry(40, 0.1, 2);
  const grass1 = new THREE.Mesh(grassGeometry1, grassMaterial);
  grass1.position.set(0, 0.05, 11);
  grass1.receiveShadow = true;
  scene.add(grass1);
  
  const grass2 = new THREE.Mesh(grassGeometry1, grassMaterial);
  grass2.position.set(0, 0.05, -11);
  grass2.receiveShadow = true;
  scene.add(grass2);
  
  // 南北向道路两侧
  const grassGeometry2 = new THREE.BoxGeometry(2, 0.1, 40);
  const grass3 = new THREE.Mesh(grassGeometry2, grassMaterial);
  grass3.position.set(11, 0.05, 0);
  grass3.receiveShadow = true;
  scene.add(grass3);
  
  const grass4 = new THREE.Mesh(grassGeometry2, grassMaterial);
  grass4.position.set(-11, 0.05, 0);
  grass4.receiveShadow = true;
  scene.add(grass4);
  
  // 添加一些树木（简单立方体表示）
  const treeMaterial = new THREE.MeshLambertMaterial({ color: 0x2d6a4f });
  
  for (let i = 0; i < 20; i++) {
    // 随机位置，避开道路
    let x, z;
    do {
      x = (Math.random() - 0.5) * 40;
      z = (Math.random() - 0.5) * 40;
    } while (Math.abs(x) < 8 && Math.abs(z) < 8);
    
    // 随机高度
    const height = Math.random() * 3 + 1;
    
    const treeGeometry = new THREE.CylinderGeometry(0.3, 0.5, height);
    const tree = new THREE.Mesh(treeGeometry, treeMaterial);
    tree.position.set(x, height / 2, z);
    tree.castShadow = true;
    tree.receiveShadow = true;
    scene.add(tree);
  }
}

// 创建车辆
function createVehicles() {
  // 车辆材质
  const carMaterial = new THREE.MeshLambertMaterial({ color: 0xf72585 });
  
  // 创建车辆模型（简单立方体）
  const carGeometry = new THREE.BoxGeometry(1.5, 0.8, 3);
  
  // 创建车辆路径
  // 路径1：沿东西向道路向东
  vehiclePaths.push(new THREE.CatmullRomCurve3([
    new THREE.Vector3(-20, 0.5, 0),
    new THREE.Vector3(20, 0.5, 0)
  ]));
  
  // 路径2：沿东西向道路向西
  vehiclePaths.push(new THREE.CatmullRomCurve3([
    new THREE.Vector3(20, 0.5, 3),
    new THREE.Vector3(-20, 0.5, 3)
  ]));
  
  // 路径3：沿南北向道路向北
  vehiclePaths.push(new THREE.CatmullRomCurve3([
    new THREE.Vector3(3, 0.5, -20),
    new THREE.Vector3(3, 0.5, 20)
  ]));
  
  // 路径4：沿南北向道路向南
  vehiclePaths.push(new THREE.CatmullRomCurve3([
    new THREE.Vector3(-3, 0.5, 20),
    new THREE.Vector3(-3, 0.5, -20)
  ]));
  
  // 创建车辆
  for (let i = 0; i < 4; i++) {
    const car = new THREE.Mesh(carGeometry, carMaterial);
    car.castShadow = true;
    car.receiveShadow = true;
    scene.add(car);
    vehicles.push(car);
    vehicleTimes.push(Math.random() * 10); // 随机初始时间
  }
}

// 更新车辆位置
function updateVehicles(deltaTime) {
  for (let i = 0; i < vehicles.length; i++) {
    const car = vehicles[i];
    const path = vehiclePaths[i];
    const time = vehicleTimes[i] + deltaTime;
    
    // 循环路径
    const t = (time % 10) / 10; // 假设路径需要10秒完成
    
    // 获取路径上的位置和方向
    const position = path.getPoint(t);
    const tangent = path.getTangent(t);
    
    // 更新车辆位置
    car.position.copy(position);
    
    // 更新车辆方向
    car.lookAt(position.clone().add(tangent));
    
    // 保存时间
    vehicleTimes[i] = time;
  }
}

// 窗口大小变化处理
function onWindowResize() {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
}

// 动画循环
function animate() {
  requestAnimationFrame(animate);
  
  const deltaTime = clock.getDelta();
  
  // 更新控制器
  controls.update();
  
  // 更新车辆
  updateVehicles(deltaTime);
  
  // 渲染场景
  renderer.render(scene, camera);
}

// 生命周期钩子
onMounted(() => {
  initScene();
  animate();
});

onUnmounted(() => {
  // 清理资源
  window.removeEventListener('resize', onWindowResize);
  renderer.dispose();
  
  // 清理几何体和材质
  buildings.forEach(building => {
    building.geometry.dispose();
    (building.material as THREE.Material).dispose();
  });
  
  vehicles.forEach(vehicle => {
    vehicle.geometry.dispose();
    (vehicle.material as THREE.Material).dispose();
  });
  
  // 清理场景
  scene.clear();
});
</script>

<template>
  <div ref="container" class="city-container"></div>
</template>

<style scoped>
.city-container {
  width: 100vw;
  height: 100vh;
  overflow: hidden;
}
</style>

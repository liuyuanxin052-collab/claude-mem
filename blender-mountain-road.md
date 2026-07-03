---
name: blender-mountain-road
description: Blender山区三级公路200m精细模型，含边坡/挡土墙/护栏/标线，v8自然化版本
metadata: 
  node_type: memory
  type: project
  originSessionId: 82fce932-ace3-493c-ba57-793ec6a82d88
---

# Blender 山区三级公路模型

## 项目位置
- 主脚本: `E:\blender\road_project\mountain_road.py`
- 模型文件: `E:\blender\road_project\output\road_v8.blend`
- 设计文档: `E:\blender\road_project\docs\2026-06-13-mountain-road-design.md`
- Blender: `D:/steam/steamapps/common/Blender/blender.exe` (v5.1.2 中文UI)

## 道路参数
- 三级公路, 200m直线, 路面7.0m, 双向2%路拱横坡
- 路缘石0.25m宽×0.18m高, 顶部3cm倒角
- 左侧: 排水沟0.4×0.5m + 碎落台0.6m + 两级挖方坡(各4m, 1:1) + 中间碎落台1m
- 右侧: 悬臂L形挡土墙H=4.5m(底板2.5m) + 帽石悬挑10cm + 两级填方坡(各4.5m, 1:1.5) + 中间平台2m
- 双侧波形护栏W-beam截面 + 立柱2m间距 + 反光标识8m间距
- 路面标线: 白色边线 + 黄色中心虚线 + 路肩警示标线

## 当前版本 v8 (2026-06-13)
- 统一路面单mesh(含路缘石), 无模块缝隙
- 边坡: 纯绿色植被 (0.16-0.20, 0.34-0.38, 0.13-0.17)
- 挡土墙: 土色 (0.33, 0.28, 0.19)
- 混凝土: 暖灰系 (路缘/沟/帽石 0.41-0.46)
- 沥青: 深灰 (0.18, 0.18, 0.20)
- 边坡Cloud置换修改器(0.22-0.45m强度)模拟自然不规则表面
- Bmesh细分(3-5次) + Voronoi纹理 + Bump映射
- 墙体无缺口连续面(伸缩缝/泄水孔已移除)
- 排水沟独立模块(不参与置换)
- Cycles渲染 128 samples + denoising

## 模块结构
1. RoadSurface — 统一路面13顶点(含路缘石)
2. Ditch + DitchGrate — 排水沟独立
3. CutSlope_Upper + MidBench + CutSlope_Lower — 左侧两级挖方
4. RetainingWall + WallCoping — L形挡墙+帽石
5. FillSlope_Upper + FillBench + FillSlope_Lower — 右侧两级填方
6. Guardrail_Right + Guardrail_Left — 双侧护栏+立柱+反光
7. 交通标线 — 白边线+黄中心虚线+路肩警示线

## 运行方式
```bash
"D:/steam/steamapps/common/Blender/blender.exe" --background --python "E:/blender/road_project/mountain_road.py"
```

## 待完成
- 测试L=200m全长效果
- 可能需要进一步调整材质细节
- 可考虑添加植被粒子系统

## 节点名称注意
Blender 5.1.2 中文UI: 材质节点用类型查找而非名称
- "原理化 BSDF" (Principled BSDF) → 用 `node.type == 'BSDF_PRINCIPLED'` 查找
- "材质输出" (Material Output) → `node.type == 'OUTPUT_MATERIAL'`
- Material.use_nodes / World.use_nodes 在 Blender 6.0 将被移除 (5.1.2 仍可用)

## 相关记忆
- [[file-storage-preference]] — E盘存储

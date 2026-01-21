<template>
    <div class="ol-layer-tree">
      <el-tree
        ref="treeRef"
        :data="treeData"
        :props="treeProps"
        node-key="id"
        default-expand-all
        draggable
        @node-drop="handleNodeDrop"
      >
        <template #default="{ node, data }">
          <div class="custom-tree-node">
            <el-checkbox
              v-model="data.visible"
              @change="handleVisibilityChange(data, $event)"
              @click.stop
            />
            <span class="layer-name">{{ data.label }}</span>
          </div>
        </template>
      </el-tree>
    </div>
  </template>
  
  <script setup lang="ts">
  import { ref, computed, watch, onMounted, onUnmounted } from 'vue'
  import { ElTree, ElCheckbox } from 'element-plus'
  import type Map from 'ol/Map'
  import type BaseLayer from 'ol/layer/Base'
  import type Collection from 'ol/Collection'
  
  interface TreeNode {
    id: string
    label: string
    visible: boolean
    layer?: BaseLayer
    children?: TreeNode[]
  }
  
  interface Props {
    map: Map | null
  }
  
  const props = defineProps<Props>()
  
  const treeRef = ref<InstanceType<typeof ElTree>>()
  const treeData = ref<TreeNode[]>([])
  
  const treeProps = {
    children: 'children',
    label: 'label'
  }
  
  let layerChangeKey: any = null
  
  // 将 OpenLayers 图层转换为树节点
  const layerToNode = (layer: BaseLayer, index: number): TreeNode => {
    const properties = layer.getProperties()
    const name = properties.name || `图层 ${index + 1}`
    
    return {
      id: `layer-${index}`,
      label: name,
      visible: layer.getVisible() ?? true,
      layer: layer
    }
  }
  
  // 从地图获取所有图层并转换为树结构
  const updateTreeData = () => {
    if (!props.map) {
      treeData.value = []
      return
    }
  
    const layers = props.map.getLayers().getArray()
    treeData.value = layers.map((layer, index) => layerToNode(layer, index))
  }
  
  // 处理图层显隐变化
  const handleVisibilityChange = (node: TreeNode, visible: boolean) => {
    if (node.layer) {
      node.layer.setVisible(visible)
    }
  }
  
  // 处理拖拽排序
  const handleNodeDrop = (draggedNode: any, dropNode: any, dropType: string) => {
    if (!props.map) return
  
    const layers = props.map.getLayers()
    const draggedIndex = treeData.value.findIndex(item => item.id === draggedNode.data.id)
    const dropIndex = treeData.value.findIndex(item => item.id === dropNode.data.id)
  
    if (draggedIndex === -1 || dropIndex === -1) return
  
    const draggedLayer = treeData.value[draggedIndex].layer
    if (!draggedLayer) return
  
    // 计算新的索引位置
    let newIndex = dropIndex
    if (dropType === 'after') {
      newIndex = dropIndex + 1
    }
  
    // 从集合中移除
    layers.remove(draggedLayer)
  
    // 插入到新位置
    const insertIndex = Math.min(newIndex, layers.getLength())
    const collection = layers as Collection<BaseLayer>
    collection.insertAt(insertIndex, draggedLayer)
  
    // 更新树数据
    updateTreeData()
  }
  
  // 监听地图图层变化
  const setupMapListeners = () => {
    if (!props.map) return
  
    const layers = props.map.getLayers()
    
    // 监听图层添加/移除
    layerChangeKey = layers.on(['add', 'remove'], () => {
      updateTreeData()
    })
  
    // 监听每个图层的可见性变化
    const layersArray = layers.getArray()
    layersArray.forEach(layer => {
      layer.on('change:visible', () => {
        updateTreeData()
      })
    })
  }
  
  const removeMapListeners = () => {
    if (layerChangeKey) {
      layerChangeKey.remove()
      layerChangeKey = null
    }
  }
  
  // 监听 map prop 变化
  watch(() => props.map, (newMap, oldMap) => {
    if (oldMap) {
      removeMapListeners()
    }
    
    if (newMap) {
      updateTreeData()
      setupMapListeners()
    }
  }, { immediate: true })
  
  onMounted(() => {
    if (props.map) {
      updateTreeData()
      setupMapListeners()
    }
  })
  
  onUnmounted(() => {
    removeMapListeners()
  })
  </script>
  
  <style scoped>
  .ol-layer-tree {
    padding: 12px;
    border: 1px solid #e4e7ed;
    border-radius: 4px;
    background: #fff;
    font-family: Arial, sans-serif;
  }
  
  .custom-tree-node {
    display: flex;
    align-items: center;
    flex: 1;
    padding-right: 8px;
  }
  
  .layer-name {
    margin-left: 8px;
    flex: 1;
  }
  
  .folder-icon {
    margin-left: 4px;
    color: #409eff;
  }
  
  :deep(.el-tree-node__content) {
    height: 32px;
  }
  
  :deep(.el-checkbox) {
    margin-right: 0;
  }
  </style>
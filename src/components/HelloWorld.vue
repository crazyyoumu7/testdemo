<template>
  <div class="hello">
    <el-select 
        v-model="selectedMothers" 
        multiple 
        collapse-tags 
        placeholder="请选择" 
        @change="handleMotherChange">
    <el-option
      v-for="item in visibleMotherOptions"
      :key="item.value"
      :label="item.label"
      :value="item.value">
    </el-option>
  </el-select>

  <el-select
    v-model="selectedChildren"
    multiple
    collapse-tags
    style="margin-left: 20px;"
    placeholder="请选择"
    @change="handleChildChange">
    <el-option
      v-for="item in visibleChildOptions"
      :key="item.value"
      :label="item.label"
      :value="item.value">
    </el-option>
  </el-select>
  </div>
</template>

<script>
export default {
  name: 'HelloWorld',
  props: {
    msg: String
  },
  data() {
    return {
        // 所有选项
      allMotherOptions : [
        { value: 'M1', label: '母项1' },
        { value: 'M2', label: '母项2' },
        { value: 'M3', label: '母项3' },
      ],

    allChildOptions : [
        { value: 'C1', label: '子项1', group: 'M1' },
        { value: 'C2', label: '子项2', group: 'M1' },
        { value: 'C3', label: '子项3', group: 'M2' },
        { value: 'C4', label: '子项4', group: 'M3' },
        { value: 'C5', label: '子项5', group: 'M3' },
      ],
// 当前 select 显示的数据
    visibleMotherOptions: [],
    visibleChildOptions:[],

    // 选中的值
    selectedMothers: [],
    selectedChildren: [],

    // 当前模式（null | 'motherFirst' | 'childFirst'）
    mode: null,
      }
  },
  created() {
    this.visibleMotherOptions = this.allMotherOptions
    this.visibleChildOptions = this.allChildOptions
  },
    methods: {
      handleMotherChange(val) {
        this.selectedMothers = val
        console.log("val",val)
        // 判断当前模式
        if (!this.mode) {
          this.mode = 'motherFirst'
        }

        if (this.mode === 'motherFirst') {
          // 母选子：根据母项筛子项
          const selectedSet = new Set(val)
          this.visibleChildOptions = this.allChildOptions.filter(child => selectedSet.has(child.group))

          // 如果子项中存在不属于当前母项的值，剔除掉
          const visibleChildValues = new Set(this.visibleChildOptions.map(i => i.value))
          this.selectedChildren = this.selectedChildren.filter(val => visibleChildValues.has(val))
        }

        // 如果母项值被清空，则重置
        if (val.length === 0 && this.selectedChildren.length === 0) {
          this.resetToAll()
        }
      },

      handleChildChange(val) {
        this.selectedChildren = val

        if (!this.mode) {
          this.mode = 'childFirst'
        }

        if (this.mode === 'childFirst') {
          // 子选母：根据子项筛母项
          const selectedGroups = new Set(
            this.allChildOptions.filter(item => val.includes(item.value)).map(item => item.group)
          )
          this.visibleMotherOptions = this.allMotherOptions.filter(mother => selectedGroups.has(mother.value))

          // 如果母项中存在不属于子项所在组的值，剔除掉
          const visibleMotherValues = new Set(this.visibleMotherOptions.map(i => i.value))
          this.selectedMothers = this.selectedMothers.filter(val => visibleMotherValues.has(val))
        }

        // 如果子项值被清空，则重置
        if (val.length === 0 && this.selectedMothers.length === 0) {
          this.resetToAll()
        }
      },

      resetToAll() {
        this.mode = null
        this.visibleMotherOptions = this.allMotherOptions
        this.visibleChildOptions = this.allChildOptions
      }
    }
  }
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>
h3 {
  margin: 40px 0 0;
}
ul {
  list-style-type: none;
  padding: 0;
}
li {
  display: inline-block;
  margin: 0 10px;
}
a {
  color: #42b983;
}
</style>

# Attributes（表格属性）
        border 是否显示纵向边框

        showSummary 是否需要合计 默认 false

        stripe 是否为斑马纹 table

        totalOption 需要合计的选项（需要开启showSummary：true）

        totalOptionData格式如下 = [{
          label: '金额', // 需要合计的表头名
          unit: '元' // 合计出来的单位名
        }]

# Events（表格的事件）
       @handleSelectionChange 当选择项发生变化时会触发该事件 参数为当前选中的值
       
       
# Attributes（分页属性）
       paginationShow 是否需要分页器 默认是true
       
       ptTotal 数据总条数
       
       pageSize 每页条数
       
       currentPage 当前页

# Events（分页的事件）
      @handlePageSize 获取当前分页的数据 参数为 page 和 size
      
      
# Attributes（操作（显示字段）属性）
      dialogData 选择显示字段数组
      dialogData格式如下 [{
         name: '我的', // 字段名
         state: true, // 选择状态
         disabled: true // 是否禁用
      }]
      
      
# Events（操作（显示字段）的事件）
     @show-field  // 获取当前的需要显示的字段
      
      
# Methods（操作（显示字段）的方法）      
     this.$refs.plTable.plDialogOpens() // 打开弹窗
      
      


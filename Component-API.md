# Attributes（表格属性）
        countHeightTime 默认值number（ 0 ） 跳到这个页面，倒计时多少秒在去计算表格高度
                                                  （主要用于页面动画效果，计算高度不准确）

        border 是否显示纵向边框

        showSummary 是否需要合计 默认 false

        stripe 是否为斑马纹 table

        sum-text 合计行第一列的文本	String 默认为‘合计’
		
	    rowKey  支持树类型的数据。此时，必须要指定 row-key

        totalOption 需要合计的选项（需要开启showSummary：true）

        totalOptionData格式如下 = [{
          label: '金额', // 需要合计的表头名
          unit: '元' // 合计出来的单位名
        }]

# Events（表格的事件）
       @handleSelectionChange 当选择项发生变化时会触发该事件 参数为当前选中的值

       @header-dragend当拖动表头改变了列的宽度的时候会触发该事件  参数为newWidth, oldWidth, column, event

# Attributes（分页属性）
       paginationShow 是否需要分页器 默认是true

       pagerCount 页码按钮的数量，当总页数超过该值时会折叠

       page-sizes	每页显示个数选择器的选项设置 [number， number，number] 默认值	[10, 20, 30, 50]

       ptTotal 数据总条数

       pageSize 每页条数

       currentPage 当前页

       paginationLayout 组件布局，子组件名用逗号分隔 (默认值 'total, sizes, prev, pager, next, jumper')

# Events（分页的事件）
      @handlePageSize 获取当前分页的数据 参数为 page 和 size


# Attributes（操作（显示字段）属性）
      dialogData 选择显示字段数组

      field-sort 显示字段是否排序 默认值为 true （使用排序前  先安装vuedraggable， npm i vuedraggable）

      dialogData格式如下 [{
         name: '我的', // 字段名
         state: true, // 选择状态
         disabled: true // 是否禁用
      }]


# Events（操作（显示字段）的事件）
     @show-field  // 获取当前的需要显示的字段


# Methods（操作（显示字段）的方法）
     this.$refs.plTable.plDialogOpens() // 打开弹窗

这是一个Markdown文件中嵌入的HTML表格示例：

<table>
  <thead>
    <tr>
      <th rowspan="2">类别</th>
      <th colspan="2">2023年销售额</th>
      <th rowspan="2">备注</th>
    </tr>
    <tr>
      <th>第一季度</th>
      <th>第二季度</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>电子产品</td>
      <td>$10,000</td>
      <td>$12,000</td>
      <td>表现良好</td>
    </tr>
    <tr>
      <td>服装</td>
      <td>$8,000</td>
      <td>$9,500</td>
      <td>稳步增长</td>
    </tr>
    <tr>
      <td colspan="3">总计</td>
      <td>$39,500</td>
    </tr>
  </tbody>
</table>

这个表格在第一行中使用了 `colspan="2"` 合并了“2023年销售额”下方的两个单元格，并在第一列和最后一列中使用了 `rowspan="2"` 合并了“类别”和“备注”的两个行。最后一行还使用了 `colspan="3"` 合并了三个单元格作为总计。
## Mermaid 语法的柱状图示例

```mermaid
barChart
 title 2023年水果销量

 section 季度销售
 Apples : 100
 Bananas : 150
 Cherries : 120
<h1>HTML 嵌入的柱状图示例</h1>

<p>这是一个包含嵌入 HTML 代码的 Markdown 文档。</p>

<div style="width:300px;height:200px;">
 <canvas id="myBarChart"></canvas>
</div>

<script>
 const ctx = document.getElementById('myBarChart').getContext('2d');
 const myChart = new Chart(ctx, {
     type: 'bar',
     data: {
         labels: ['A', 'B', 'C'],
         datasets: [{
             label: '数据',
             data: [10, 25, 15],
             backgroundColor: [
                 'rgba(255, 99, 132, 0.8)',
                 'rgba(54, 162, 235, 0.8)',
                 'rgba(255, 206, 86, 0.8)'
             ],
             borderColor: [
                 'rgba(255, 99, 132, 1)',
                 'rgba(54, 162, 235, 1)',
                 'rgba(255, 206, 86, 1)'
             ],
             borderWidth: 1
         }]
     },
     options: {
         scales: {
             y: {
                 beginAtZero: true
             }
         }
     }
 });
</script>

<p>上面的 HTML 代码创建了一个 Canvas 元素，并使用 Chart.js 库（需要提前引入）绘制了一个简单的柱状图。</p>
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
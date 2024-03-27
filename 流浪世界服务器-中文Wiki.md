# ![59f97cd930513ca5247bf7b156aae651](https://github.com/RyanYu2004/WanderingWorld/assets/142582871/e5d19591-5bf2-4c31-ab96-b34d17fcbf05)   欢迎进入流浪的世界

> 上图为本服务器所使用的图标。

***
## 建筑（时间顺序）
> 
* ### 行政大厦
 _（在建）_   
id:`minecraft_mansion`     
好的  
<a href="https://github.com/RyanYu2004/WanderingWorld/assets/142582871/ba1ca998-40f5-438d-acfc-b196567ce5e7" target="_blank">
  <img src="https://github.com/RyanYu2004/WanderingWorld/assets/142582871/ba1ca998-40f5-438d-acfc-b196567ce5e7" width="400px" alt="行政大厦一楼休息区" title="点击查看原图">
</a>

## 自定义物品
> 

<div>
  <script src="https://cdn.plot.ly/plotly-latest.min.js"></script>
  <div id="plotly-chart"></div>
  <script>
    var data = [{
      x: [1, 2, 3, 4, 5],
      y: [1, 3, 2, 4, 5],
      type: 'scatter'
    }];

    Plotly.newPlot('plotly-chart', data);
  </script>
</div>      





from dash import dcc

dcc.Graph(
    figure={
        'data': [
            {'x': [1, 2, 3], 'y': [4, 1, 2], 'type': 'bar', 'name': 'SF'},
            {'x': [1, 2, 3], 'y': [2, 4, 5], 'type': 'bar', 'name': 'Montréal'},
        ],
        'layout': {
            'title': 'Dash Data Visualization'
        }
    }
)

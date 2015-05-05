Welcome to the parallelRoll.js wiki!
无缝滚动方法，用前引入JQuery文件
2	
3	html布局：
4	<div class="box">
5	    <span class="prev">
6	        上一张
7	    </span>
8	    <dl id="roll">
9	        <dd>
10	            <img src="images/1.jpg" />
11	        </dd>
12	        <dd>
13	            <img src="images/2.jpg" />
14	        </dd>
15	        <dd>
16	            <img src="images/3.jpg" />
17	        </dd>
18	        <dd>
19	            <img src="images/4.jpg" />
20	        </dd>
21	    </dl>
22	    <span class="next">
23	        下一张
24	    </span>
25	</div>
26	调用：
27	$(document).ready(function() {
28	 
29	    $("#roll").parallelRoll({
30	        boxName: "box",
31		      //最外层盒子类名
32		      tagName: 'li',
33		      //滚动标签元素
34		      time: 3000,
35		      //滚动间隔时间
36		      direction: 'false',
37		      // 动方向  right-->向右    left-->向左    false-->手动滚动
38		      visual: 5,
39		      //可视数
40		      prev: "prev",
41		      //向上
42		      next: "next",
43		      //向下
44		      amount: 1 // 滚动数  默认是1
45	    });
46	 
47	});
* To create a cool table first of all you need to include jquery.cooltable.js and jQuery version you are using like below :  
```js
<script src="./jquery.cooltable.js"></script>
<script src="./jquery-1.6.2.min.js"></script>
```
* You need a container such as div in your html with an id. Your table would be appended in this div :  
     `<div id="rcGrid" ></div>` 
* After you need to initialize your grid by creating an array which holds table metadata like (Column Title, key for gathering data for that column, column header style, data style etc... Must have attributes for a column are name and label. Optional attributes will be explained in [[metadata attributes]] section.
```js
var metadata = []; 
metadata.push({ name: "status", label: "Status"});
metadata.push({ name: "creditNo", label:"Credit Number"});
metadata.push({ name: "creditType", label:"Credit Type"});
metadata.push({ name: "creditCode", label: "Credit Code"});
```
* Than we need to construct our data array which contains data of the table. One thing you need to be careful about the structure of data. For a single row there is an data structure like below :  
```JSON
{id: 0,values: {"status":"Opened","creditNo":"10A3423","creditType":"RC", "creditCode":"A"}};
```
Here id attribute is generally used for identification of the row. For example if you sort or filter the row you may need to know identity of the row you have clicked. And values object inside the row object contains the values for columns. Here plug in takes the data of the column with name attribute's value. For example for status column the value of the row is Opened.

* After understanding one single row data structure you need to create a data array which holds the row objects : 
```js
var data = [];
data.push({id: 0,values: {"status":"Opened","creditNo":"10A3423","creditType":"RC", "creditCode":"A"}});
data.push({id: 1,values: {"status":"Closed","creditNo":"10A3422","creditType":"RC", "creditCode":"A"}});
data.push({id: 2,values: {"status":"Opened But Not Used","creditNo":"10A3429","creditType":"RC", "creditCode":"A"}});
data.push({id: 3,values: {"status":"Opened","creditNo":"10A3444","creditType":"RC", "creditCode":"A"}});
``` 
* Finally we have got our metadata and data arrays. Now if we want we can create a rowSettings array for adjusting css of rows, row hover style and row functions when we trigger an event such as 'click', 'dblclick' :  
```js
	function rowDblClicked(event) {
		alert('dbl click occurred event data:'+event.data.values.creditNo);
	}
	
	function rowClicked(event) {
		alert('click occurred event data:'+event.data.id);
	}
	
	var rowSettings = {evenRowStyle:{"background":"#d8e6f0"},oddRowStyle:{"background":"#fcfcfc"},
        hoverStyle:{"background-color":"#99CCFF"},rowFunctions:
        [{eventType:"dblclick",functionToCall:rowDblClicked},{eventType:"click",functionToCall:rowClicked}]};
```
All attributes above are optional. You can give your css for an even row or an odd row with jQuery css syntax. If you want to change the row's style while mouse over you can use hoverStyle attribute. If you want to bind events over row you can use rowFunctions attribute. It's type should be array even if you just bind one event. You can define your own functions and you will receive row data from event.data object. If you don't want any settings for rowSettings you can just leave it as null.

* Finally it is time to draw our table before drawing it one last thing to remember. If you want pagination you can pass it to the constructor of CoolGrid object if you want a table without pagination just leave it null or don't write.

```js
	var pageSize = 6;
	tablo = new CoolTable('rcGrid',metadata,data,'coolgrid',pageSize,rowSettings);
	tablo.drawTable();
```	

Above rcGrid is the id of the div which will host our table, metadata array is the array which holds column info, rowData is the real data which we want to show in our table, 'crmgrid' is the css class for our table, pageSize is the size of the one page and which enables pagination and finally rowSettings holds the css info and functions which would be called when a specified event occurs.
* you can use below css or create your own css to change look and feel of the table. To change the css of the paginator you need to create a css class with the [name of the table class] + 'Paginator'. For example my table's class was coolgrid so the name of the paginator class became **coolgridPaginator**
```css
table.coolgrid { border-collapse: collapse; border: 1px solid #6287a5; width: 540px;}
table.coolgrid td, table.crmgrid th { padding: 2px; border: 1px solid #6287a5; font-size: 9px;}
table.coolgrid th { background: #E5E5E5;  font-size: 10px;}
tr. coolgridPaginator td{background: #ffffff; text-align: center; font-size: 10px;}
```	
* After all our final html will be like this :
```html
<html>
	<head>
		<script src="./jquery.cooltable.js"></script>
		<script src="./jquery-1.6.2.min.js"></script>
		<style>
		table.coolgrid { border-collapse: collapse; border: 1px solid #6287a5; width: 540px;}
		table.coolgrid td, table.coolgrid th { padding: 2px; border: 1px solid #6287a5; font-size: 9px;}
		table.coolgrid th { background: #E5E5E5;  font-size: 10px;}
		tr.coolgridPaginator td{background: #ffffff; text-align: center; font-size: 10px;}
		</style>
	</head>
	<body>
		<div id="rcGrid" ></div>
		<script>
			var metadata = []; 
			metadata.push({ name: "status", label: "Status"});
			metadata.push({ name: "creditNo", label:"Credit Number"});
			metadata.push({ name: "creditType", label:"Credit Type"});
			metadata.push({ name: "creditCode", label: "Credit Code"});
			
			var data = [];
			data.push({id: 0,values: {"status":"Opened","creditNo":"10A3423","creditType":"RC", "creditCode":"A"}});
			data.push({id: 1,values: {"status":"Closed","creditNo":"10A3422","creditType":"RC", "creditCode":"A"}});
			data.push({id: 2,values: {"status":"Opened But Not Used","creditNo":"10A3429","creditType":"RC", "creditCode":"A"}});
			data.push({id: 3,values: {"status":"Opened","creditNo":"10A3444","creditType":"RC", "creditCode":"A"}});
			
			function rowDblClicked(event) {
			        alert('dbl click occurred event data:'+event.data.values.creditNo);
			    }

			    function rowClicked(event) {
			        alert('click occurred event data:'+event.data.id);
			    }

			    var rowSettings = {evenRowStyle:{"background":"#d8e6f0"},oddRowStyle:{"background":"#fcfcfc"},
			        hoverStyle:{"background-color":"#99CCFF"},rowFunctions:
			        [{eventType:"dblclick",functionToCall:rowDblClicked},{eventType:"click",functionToCall:rowClicked}]};
				 var pageSize = 6;
				    tablo = new CoolTable('rcGrid',metadata,data,'coolgrid',pageSize,rowSettings);
				    tablo.drawTable();
		</script>
	</body>
</html>
```

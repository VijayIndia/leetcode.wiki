**General Greedy Algorithm Structure:** <br>

getOptimal(Items arr[],int n){<br>
   &nbsp;&nbsp;&nbsp;1.Initialize: result=0<br>
   &nbsp;&nbsp;&nbsp;2.while(all items are not considered)<br>
   &nbsp;&nbsp;&nbsp;{<br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i=selectAnItem()<br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if(feasible(i))<br>
          &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;res=res+i<br>
   &nbsp;&nbsp;&nbsp;}<br>
   &nbsp;&nbsp;&nbsp;3.return result<br>

**Greedy Algorithm will not always work:** <br>

coins[]={18,1,10}<br> amount=20<br>
Greedy approach will select 18 - 1 coin , 1 - 2 coins , so totally 3 coins , but  if we pick 10 - 2 coins which will be lesser than greedy approach.so greedy approach won't work all the time<br> 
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
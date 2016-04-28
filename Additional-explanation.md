### crossProduct()

**where do these come from?**

n1 = (i+1) mod 3

n2 = (i+2) mod 3

**well,**

vector a = [a(0), a(1), a(2)]
vector b = [b(0), b(1), b(2)]

_remember: Java arrays are zero-based_

<table>
 <tr>
  <th>iteration of the for-loop, index of the tempVector result</th>
  <th>formula for the vector's element</th>
  <th>index for first element of vector a</th>
  <th>index for first element of vector b</th>
  <th>index for second element of vector a</th>
  <th>index for second element of vector b</th>
 </tr>
 <tr>
  <td>0</td>
  <td>a(1).b(2)-a(2).b(1)</td>
  <td> 1 </td>
  <td> 2 </td>
  <td> 2 </td>
  <td> 1 </td>
 </tr>
  <td>1</td>
  <td>a(2).b(0)-a(0).b(2)</td>
  <td> 2 </td>
  <td> 0 </td>
  <td> 0 </td>
  <td> 2 </td>
 </tr>
 <tr>
  <td>2</td>
  <td>a(0).b(1)-a(1).b(0)</td>
  <td> 0 </td>
  <td> 1 </td>
  <td> 1 </td>
  <td> 0 </td>
 </tr>  
 <tr>
  <td> <b> i </b> </td>
  <td> - </td>
  <td> <b>(i+1) mod 3</td>
  <td> <b>(i+2) mod 3</td>
  <td> <b>(i+2) mod 3</td>
  <td> <b>(i+1) mod 3</td>
 </tr> 
</table>
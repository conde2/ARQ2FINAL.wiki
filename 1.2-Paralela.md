<hr>
<h4>Versão SIMD</h4>

A versão SIMD foi feita usando SSE  (Streaming SIMD Extensions), junto com inline Assembly. Ela funciona executando paralelamente as operações matemáticas que estão presentes dentro dos loops, para cada coordenada X e Y da tela, diversas operações de adição e multiplicação são feitas. Para isso, usamos os registradores de paralelização xmm0 - xmm8 e então aplicamos as instruções SSE sobre o algorítimo original.

<img src="http://i.imgur.com/noUcw32.png"></img>

<hr>
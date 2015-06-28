<h4>Comparação de desempenho</h4>

Para comparação de desempenho, foram coletados 3 valores de tempo de execução para  cada versão do algorítimo (original, serial e SIMD) e então foi feito uma média aritmética destes valores, lembrando que em todos os casos de teste foi utilizado a mesma imagem. Os resultados foram os seguintes:

<hr>

<table style="width:100%">
  <tr>
    <td></td>
    <td>Original</td>		
    <td>Serial</td>
    <td>Paralelo</td>
  </tr>
  <tr>
    <td>Execução 1:</td>
    <td>82.008</td>		
    <td>85.666</td>
    <td>81.096</td>
  </tr>
  <tr>
    <td>Execução 2:</td>
    <td>81.646</td>		
    <td>85.844</td>
    <td>80.846</td>
  </tr>
  <tr>
    <td>Execução 3:</td>
    <td>81.420</td>		
    <td>85.848</td>
    <td>80.227</td>
  </tr>
  <tr>
    <td>Média:</td>
    <td>81.646</td>		
    <td>85.844</td>
    <td>80.846</td>
  </tr>
</table>

Teste realizados utilizando as configurações a seguir: <br>

Compilador: Visual Studio 2013 (v120)<br>
Processador: Intel(R) Core(TM) i7-3537U CPU @ 2.00GHz 2.00GHz<br>
Memória (RAM) 8,00GB (utilizável 7,87GB)<br>
Tipo do sistema: Windows 7 Ultimate 64 Bits<br>

<img src="http://i.imgur.com/5tWB2Xd.png"></img>

<br>
Podemos concluir portanto que a versão Paralela ficou levemente mais rápida que as outras versões, e portanto obtivemos um bom resultado.
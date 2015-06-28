<h4>Versão serial</h4>

Para desenvolver a versão serial, o código original foi modificado usando inline assembly e feito mudanças no assembly na tentativa de acelerar o algorítimo. 
Primeiramente, focamos nos loops, pois são neles que a maior parte das execuções ocorrem, então para todas as instruções em C fornecidas dentro dos loops, optimizamos usando inline assembly, na tentativa de obter um melhor desempenho.

<img src=""></img>

<hr>
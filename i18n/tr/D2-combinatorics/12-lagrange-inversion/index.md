---
title: "Lagrange ters çevirmesi ve ağaçların sayımı"
source: content/D2-combinatorics/12-lagrange-inversion/index.md
source_hash: "1d6eb748"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$1, 2, 3, 4$ köşeleri üzerinde 16 ağaç vardır. @fig:lgi-opening içindeki resimde görüldüğü gibi, bunların on ikisi yol, dördü yıldızdır. D1, etiketli $n$ köşe üzerindeki ağaçları Prüfer koduyla saydı ve $n^{n-2}$ buldu. Bölüm 8, köklü ağaçların serisi için $T = x \, e^{T}$ denklemini buldu, ama $n^{n-1}$ sayısını D1'den aldı. Bu bölüm sayıyı doğrudan denklemin kendisinden okur. Lagrange'ın bir formülü şunu verir:
$$ [x^n] \, T = \frac{1}{n} [w^{n-1}] \, e^{n w} = \frac{n^{n-1}}{n!} , $$
ve her ağacın kök için $n$ seçeneği vardır, bu da yine $n^{n-2}$ verir.

::: figure fig:lgi-opening {fig=d2-lgi-opening width=1.0}
$1, 2, 3, 4$ köşeleri üzerindeki 16 ağaç. 12 yol birinci renkle, 4 yıldız ikinci renkle boyanmıştır. Bir yol, dört köşenin, ters çevirme farkıyla bir sıralamasıdır, bu yüzden $4!/2 = 12$ yol vardır. Bir yıldız ise merkeziyle belirlenir.
:::

Birçok ağaç sınıfının $T = x \, \phi(T)$ biçiminde bir denklemi vardır. Bir ağaç, bir kök ile alt ağaçlardan oluşan bir dizi ya da kümeden oluşur ve $\phi$, bir düğümün kaç alt ağacı olabileceğini kaydeder. Bölüm 7'deki düzlem ağaçlarında $\phi(w) = 1/(1 - w)$, üçlü ağaçlarda $\phi(w) = (1 + w)^3$, köklü etiketli ağaçlarda $\phi(w) = e^w$ olur. Lagrange formülü bu denklemlerin hepsini birden çözer. Seriler için ters problemi de çözer: $y = f(x)$ verildiğinde $x$'i $y$ cinsinden bir seri olarak bulun.

Formülü iki kez ispatlıyoruz. Birinci ispat, formal Laurent serileriyle yapılan cebirdir. İkinci ispat, Bölüm 1'deki devir lemmasıyla yapılan bir ağaç sayımıdır ve $1/n$ çarpanının neden ortaya çıktığını gösterir. P1 ile kurulan bir Bağlantı kısmı, aynı formülü rastgele bir soy ağacının büyüklüğü hakkında bir ifade olarak okur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir formal kuvvet serisi için $T = x \, \phi(T)$ denklemini yineleme ile ve Lagrange formülüyle çözmek;
- $T^k$ kuvvetlerinin ve bir $H(T)$ fonksiyonunun katsayılarını bulmak;
- Lagrange formülünü formal rezidülerle ve devir lemmasıyla ispatlamak;
- çocuk sayıları verilmiş düzlem ağaçlarını saymak ve Catalan sayılarını ve Fuss-Catalan sayılarını bulmak;
- köklü etiketli ağaçları, kökleri verilmiş ormanları ve dereceleri verilmiş ağaçları saymak ve Cayley formülünü ikinci kez ispatlamak;
- $[n]$ kümesinin dönüşümleri için Lagrange-Bürmann formülünü, Abel özdeşliğini ve Lambert $W$ fonksiyonunu kullanmak;
- düzgün dağılımlı rastgele bir düzlem ağacı örneklemek ve bir Galton-Watson ağacının büyüklüğünü Lagrange formülünden okumak.

## Ön koşullar

D1'den [[formal-power-series|formal kuvvet serilerini]], [[catalan-number|Catalan sayılarını]], [[multinomial-coefficient|multinom katsayılarını]] ve Bölüm 11'deki [[pruefer-code|Prüfer kodunu]] bilmeniz gerekir. Bu kitaptan Bölüm 1'deki [[cycle-lemma|devir lemmasını]] ve [[plane-tree|düzlem ağaçlarını]], Bölüm 7'deki [[combinatorial-class|kombinatoryal sınıfları]], Bölüm 8'deki [[exponential-generating-function|üstel üreteç fonksiyonları]] ve [[functional-graph|fonksiyon çizgelerini]] bilmeniz gerekir. Rastgele ağaçlar hakkındaki Bağlantı kısmı, Bölüm 11'deki Stirling formülünü ve P1'in dallanma süreçlerini kullanır.

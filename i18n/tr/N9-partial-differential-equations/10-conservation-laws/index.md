---
title: "Korunum yasaları, şoklar ve entropi çözümleri"
source: content/N9-partial-differential-equations/10-conservation-laws/index.md
source_hash: "96e2e9f2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Arabalar tek şeritli bir yolda bir trafik ışığına doğru gidiyor. Işık kırmızıya dönüyor. İlk araba duruyor, sonraki onun arkasında duruyor ve bir kuyruk büyüyor. Hiçbir araba hiçbir zaman geriye gitmez, ama kuyruğun sonu gider: gelen arabalara doğru ilerler. Işık yeşile döndüğünde ikinci bir sinyal kuyruk boyunca geriye doğru ilerler ve arabalar birbiri ardına hareket eder. @fig:pcs-opening içindeki resim arabaların yollarını gösteriyor.

::: figure fig:pcs-opening {fig=n9-pcs-opening width=0.85}
@sec:pcs-opening kısmının modelinde arabaların yolları; $x$ yeri yatay, $t$ zamanı düşeydir. $x = 0$'daki ışık $0 < t < 3$ için kırmızıdır (kalın doğru parçası). Arabalar, en büyük değerinin $\frac14$'ü olan yoğunlukla ve $\frac34$ hızıyla gelir. Kuyruğun sonu, kuyruğun son arabasının hareket ettiği $(-1, 4)$ noktasına kadar, $\frac14$ hızıyla geriye doğru ilerler (soldaki kalın doğru). Ondan sonra kalın çizgi $x = \frac12 (t - 3) - \frac32 \sqrt{t - 3}$ eğrisidir.
:::

Kuyruğun sonunda arabaların yoğunluğu sıçrar. Trafiğin denklemi $u_t + f(u)_x = 0$ türevler içerir, bir sıçramada ise türev yoktur. Demek ki denklem daha geniş bir çözüm kavramı gerektirir ve bu bölüm doğru olanı bulur.

İlk deneme, denklemi pürüzsüz fonksiyonlarla test etmektir. Bu, bir sıçramanın hızını verir, ama aynı veriler için çok fazla çözüme izin verir. Her gerçek akışkanda bulunan küçük bir viskozite bunlardan birini seçer. Bu seçim bir eşitsizlikler ailesi olarak yazılabilir. Bu eşitsizlikler bölümün merkezindeki teoreme götürür: iki çözüm ortalamada hiçbir zaman birbirinden uzaklaşmaz. Dışbükey $f$ için çözüm, içinde bir minimum olan bir formülle, Bölüm 9'un formülüyle verilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir doğru üzerindeki bir dengeyi korunum yasası olarak yazmak;
- bir sıçramanın hızını bulmak ve sıçramaları olan bir fonksiyonun bir çözüm olup olmadığını test etmek;
- dışbükey, içbükey ve genel $f$ için hangi sıçramalara izin verildiğine karar vermek;
- çözümün biricik olduğunu ve verilere sürekli bağlı olduğunu ispatlamak;
- Riemann problemini çözmek ve birbiriyle ya da bir yelpazeyle buluşan şokları izlemek;
- dışbükey $f$ için çözümü bir minimumdan hesaplamak ve onu uzun zamanlar için betimlemek;
- küçük bir viskozitenin nasıl bir şoka götürdüğünü kesin bir formülle açıklamak;
- şokları doğru hızla hareket ettiren bir şema programlamak.

## Ön koşullar

Bölüm 2'den kırılma zamanını (@thm:pfo-breaking) ve rüzgâr yönlü şemayı (@sec:pfo-upwind) bilmeniz gerekir. Bölüm 5'ten ısı denklemi için Cauchy probleminin çözümünü (@thm:pht-cauchy), Bölüm 9'dan ise $L$ fonksiyonuyla (@prop:phj-duality) birlikte Hopf-Lax formülünü (@thm:phj-hopf-lax) ve Rademacher teoremini (@prop:phj-rademacher) bilmeniz gerekir.

@sec:pcs-contraction ve @sec:pcs-lax-oleinik içindeki ispatlar N6'nın Lebesgue integralini kullanır: Fubini teoremi (@thm:fub-fubini), baskın yakınsaklık (@thm:mct-dominated), Lebesgue noktaları (@thm:ldiff-lebesgue-differentiation), ötelemenin $L^1$'de sürekliliği (@prop:lsp-translation) ve [[mollifier|yumuşatıcılar]] (@prop:lsp-mollify).

Bütün fonksiyonlar gerçektir ve bir tek uzay değişkeni, $x$, vardır. $(x, t)$ düzleminin bir $D$ açık kümesi üzerindeki bir *test fonksiyonu*, desteği kompakt olan ve $D$ içinde kalan, $C^1$ sınıfından bir fonksiyondur. Bütün $x$'ler ve bütün $t > 0$'lar üzerinden integral için $\iint$ yazarız. $|u| \le B$ olan sınırlı bir fonksiyon ve bir $f \in C^1(\mathbb{R})$ akısı için şu sayı
$$ M = \max_{|w| \le B} |f'(w)| $$ {#eq:pcs-speed-bound}
$f$'nin $[-B, B]$ üzerindeki bir Lipschitz sabitidir. En büyük hız bu olacaktır.

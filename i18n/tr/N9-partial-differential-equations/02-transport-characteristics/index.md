---
title: "Taşıma denklemleri ve karakteristikler yöntemi"
source: content/N9-partial-differential-equations/02-transport-characteristics/index.md
source_hash: "cdc97762"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir fabrika bir duman bulutu bırakıyor ve 3 m/s hızla esen düzenli bir rüzgâr onu düz bir yol boyunca taşıyor. Yolun 900 m ilerisindeki bir istasyon dumanın derişimini ölçüyor. Şimdi ölçtüğü, fabrikanın 300 saniye önce bıraktığıdır. $u(x, t)$ derişimi iki değişkene bağlıdır ve bir kısmi diferansiyel denklemi, $u_t + 3u_x = 0$'ı sağlar. Ama rüzgârla birlikte hareket eden bir gözlemci hiçbir değişiklik görmez. @fig:pfo-opening içindeki resim iki bakış açısını da gösteriyor.

::: figure fig:pfo-opening {fig=n9-pfo-opening width=0.95}
(a) Bir $g$ profili $b = 1$ hızıyla sağa ilerler ve biçimini korur; zamanlar $0$, $1$ ve $2$'dir. (b) $(x, t)$ düzlemi. $u(x, t) = g(x - bt)$ çözümü her $x = \xi + bt$ doğrusu boyunca sabittir ve kalın doğru tepeyi taşır.
:::

Bu bölüm birinci mertebeden denklemleri bu yolla çözer. Böyle bir denklem, $u$'nun bir eğri ailesi boyunca türevini belirler, dolayısıyla her eğri üzerinde bir adi diferansiyel denklemdir. N4, eğrilerin varlığını ve başlangıç noktasına pürüzsüz bağımlılıklarını verir.

Şimdi hız $u$'nun kendisine bağlı olsun: büyük değerler küçüklerden daha hızlı ilerler. Eğriler yine düz doğrulardır, ama artık paralel değildir ve ikisi buluşabilir. $u(x, 0) = \frac{1}{1 + x^2}$ pürüzsüz başlangıcı ve $u_t + uu_x = 0$ denklemi için pürüzsüz bir çözüm $t = \frac{8}{3\sqrt3} = 1.5396$'ya kadar vardır, daha ileride yoktur. Bu sayı nasıl bulunabilir ve orada ne bozulur? Bölümün merkezindeki teorem iki soruyu da cevaplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sabit $b$ ve $c$ ile $u_t + b \cdot \nabla u = f - cu$'yu çözmek ve formülü hareket eden bir noktayı izleyerek açıklamak;
- hız vektörü değişken olan bir taşıma denklemini, hız alanının akışı aracılığıyla çözmek;
- kuazi doğrusal bir denklemin karakteristik sistemini kurmak ve bir eğri ya da bir yüzey üzerindeki verilerin bir noktanın yakınında bir çözüm belirleyip belirlemediğine karar vermek;
- $u_t + a(u)u_x = 0$'ın çözümünün kırıldığı zamanı bulmak ve hiçbir $C^1$ çözümün daha ileri gitmediğini ispatlamak;
- süreklilik denklemini bir akışın Jacobi determinantıyla çözmek ve yaşlara ayrılmış bir nüfusun büyüme hızını bulmak;
- $g$'nin sıçramaları olduğunda $g(x - bt)$'nin taşıma denklemini hangi anlamda çözdüğünü söylemek;
- rüzgâr yönlü şemayı programlamak, hata sınırını ispatlamak ve zaman adımını seçmek.

## Ön koşullar

Bölüm 1'den doğrusal ve kuazi doğrusal sözcüklerini (@def:pcl-order-linear) ve taşıma denkleminin bir denge yasasından türetilişini (@sec:pcl-models) bilmeniz gerekir.

N4'ten akışları (@def:exu-flow, @thm:exu-flow), başlangıç değer problemleri için tekliği (@lem:exu-uniqueness) ve çözümlerin başlangıç değerine pürüzsüz bağımlılığını (@cor:dep-ck) bilmeniz gerekir. Liouville formülünü (@thm:dep-liouville) de bilmeniz gerekir. N2'den zincir kuralını ve ters fonksiyon teoremini (@thm:inverse-function) bilmeniz gerekir. @sec:pfo-continuity, N6'nın değişken değiştirmesini (@thm:cvar-change-of-variables), @sec:pfo-generalized ise [[mollifier|yumuşatıcıları]] (@prop:lsp-mollify) kullanır. Fubini teoremi, baskın yakınsaklık, Grönwall eşitsizliği ve @lem:li-differentiate-under da kullanılır.

$\mathbb{R}^n$'nin noktaları, sonraki bütün ciltlerde olduğu gibi, düz italiktir ve $\nabla u$ yalnızca $x$ uzay değişkenlerine göre gradyandır. Bütün fonksiyonlar gerçektir.

$u$'nun bütün birinci kısmi türevleri $\mathbb{R}^n \times [0, T)$ üzerinde varsa ve orada sürekliyse, $t = 0$'da $t$'ye göre türev sağdan alınmak üzere, $u$ orada $C^1$ sınıfındandır deriz. Böyle bir fonksiyonun, $0 < t < T$ için $u(x, -t) = 2u(x, 0) - u(x, t)$ ile, $t < 0$'a bir $C^1$ genişlemesi vardır. Demek ki zincir kuralı $t = 0$'a kadar geçerlidir. $[0, \infty) \times [0, \infty)$ üzerinde iki kenarda da aynısı kastedilir.

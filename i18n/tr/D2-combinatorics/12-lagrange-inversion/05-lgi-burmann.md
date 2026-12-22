---
title: Bürmann biçimi ve kullanımları
source: content/D2-combinatorics/12-lagrange-inversion/05-lgi-burmann.md
source_hash: "60e023ce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki kısımdaki sayımlar, $T$ serisinin ve kuvvetlerinin katsayılarıydı. Birçok sınıf, ağaçlardan bir yapı daha uygulanarak kurulur. Bir dönüşüm, köklü ağaçların devirlerinden oluşan bir kümedir ve @eq:lbl-mappings gereğince serisi $1/(1 - T)$ olur. Böyle bir sınıfın serisi, bilinen bir $H$ serisi için $H(T)$ biçimindedir. Bu kısım $H(T)$ serisinin katsayılarını bulur.

## Lagrange-Bürmann formülü

::: theorem thm:lgi-burmann (Lagrange-Bürmann formülü) {lean="none: rests on Lagrange inversion"}
$\phi$, $\phi(0) \ne 0$ olan bir formal kuvvet serisi olsun, $T = x \, \phi(T)$ ve $T(0) = 0$ olsun, $H$ de bir formal kuvvet serisi olsun.

1. $n \ge 1$ için şu eşitlik geçerlidir:
$$ [x^n] \, H(T) = \frac{1}{n} [w^{n-1}] \, H'(w) \, \phi(w)^n . $$ {#eq:lgi-burmann}
2. $n \ge 0$ için şu eşitlik geçerlidir:
$$ [x^n] \, \frac{H(T)}{1 - x \, \phi'(T)} = [w^n] \, H(w) \, \phi(w)^n . $$ {#eq:lgi-burmann-second}
:::

::: proof
1. $H(w) = \sum_k h_k w^k$ yazalım. $n \ge 1$ için $h_0$ sabiti hesaba girmez ve $k > n$ için $T^k$ serisinde $x^n$ terimi yoktur. Bu yüzden @eq:lgi-powers gereğince şu bulunur:
$$ [x^n] \, H(T) = \sum_{k=1}^{n} h_k \frac{k}{n} [w^{n-k}] \, \phi^n = \frac{1}{n} [w^{n-1}] \Bigl( \sum_{k \ge 1} k \, h_k w^{k-1} \Bigr) \phi^n , $$
ve parantez içindeki toplam $H'(w)$'dir.

2. $F(x) = \sum_m f_m x^m$ sol taraf olsun. Paydanın sabit terimi 1'dir, bu yüzden $F$ bir kuvvet serisidir. @sec:lgi-formula kısmındaki gibi $\psi = w/\phi$ olmak üzere $x = \psi(w)$ koyalım. O zaman $T(\psi(w)) = w$ olur ve şu bulunur:
$$ F(\psi(w)) = \frac{H(w)}{1 - \psi(w) \, \phi'(w)} . $$
Bölüm kuralı $\psi' = (\phi - w\phi')/\phi^2 = (1 - \psi \phi')/\phi$ verir, yani payda $\phi \, \psi'$ olur. $\psi'/\psi^{n+1}$ ile çarpalım:
$$ \sum_m f_m \, \psi^{m-n-1} \psi' = \frac{H(w)}{\phi(w) \, \psi(w)^{n+1}} = \frac{H(w) \, \phi(w)^n}{w^{n+1}} . $$
@prop:lgi-residue ile, rezidülerle yapılan ispattaki gibi, sol tarafın rezidüsü $f_n$'dir. Sağ tarafın rezidüsü $[w^n] \, H(w) \, \phi(w)^n$'dir.
:::

Birinci biçime, onu 1790'larda bulan H. H. Bürmann'ın adıyla **Lagrange-Bürmann formülü** (Lagrange-Bürmann formula) denir. İkinci biçim çoğu zaman daha basit görünür. $T = x \, \phi(T)$ eşitliğinin türevi $T'(1 - x \, \phi'(T)) = \phi(T) = T/x$ verir, yani $1/(1 - x \, \phi'(T))$ çarpanı $x T'/T$'dir.

::: example ex:lgi-raney-numbers (m-li ağaçların dizileri)
@sec:lgi-plane-trees kısmındaki gibi, iç düğümlerine göre $m$-li ağaçların serisi $B = 1 + T$ olsun ve $T = x \, (1 + T)^m$ olsun. Bu tür $k$ ağaçtan oluşan dizilerin serisi, $H(w) = (1 + w)^k$ için $B^k = H(T)$'dir. @eq:lgi-burmann gereğince $n \ge 1$ için şu bulunur:
$$ [x^n] \, B^k = \frac{k}{n} [w^{n-1}] \, (1 + w)^{mn + k - 1} = \frac{k}{n} \binom{mn + k - 1}{n - 1} = \frac{k}{mn + k} \binom{mn + k}{n} . $$
$m = 3$ ve $k = 2$ için, toplam $n = 1, 2, 3$ iç düğümü olan üçlü ağaç çiftlerinin sayısı $2, 7, 30$'dur. $k = 1$ için formül yine $C^{(m)}_n$ değerini verir.
:::

## Dönüşümler ve Abel özdeşliği

::: corollary cor:lgi-mappings (Dönüşümler) {lean="none: rests on Lagrange-Bürmann"}
$T = x \, e^T$ olsun. O zaman her $b$ sayısı için şunlar geçerlidir:
$$ \frac{1}{1 - T} = \sum_{n \ge 0} n^n \frac{x^n}{n!} , \qquad e^{bT} = \sum_{n \ge 0} b \, (b + n)^{n-1} \frac{x^n}{n!} , \qquad \frac{e^{bT}}{1 - T} = \sum_{n \ge 0} (b + n)^n \frac{x^n}{n!} $$
Burada ikinci toplamın $n = 0$ terimi 1'dir.
:::

::: proof
Burada $\phi(w) = e^w$ ve $x \, \phi'(T) = x \, e^T = T$'dir. Bu yüzden $H(w) = e^{bw}$ için @eq:lgi-burmann-second, $[x^n] \, e^{bT}/(1 - T) = [w^n] \, e^{(b + n) w} = (b + n)^n/n!$ verir. $b = 0$ durumu birinci seridir. İkinci seri için, $H'(w) = b \, e^{bw}$ olduğunda @eq:lgi-burmann, $n \ge 1$ için $[x^n] \, e^{bT} = \frac{1}{n} \cdot \frac{b \, (b + n)^{n-1}}{(n - 1)!}$ verir.
:::

Birinci seri, $[n]$ kümesinin $n^n$ dönüşümü olduğunu söyler. Bu şaşırtıcı değildir ama Bölüm 8'deki, köklü ağaçların devirlerine ayrışımı doğrular: @eq:lbl-mappings ile anlatılan yapının nesne sayısı doğrudur. İkinci seri $b = 1$ için $e^T = T/x$'tir ve Bölüm 8'deki $(n + 1)^{n-1}$ köklü ormanı verir. Aynı yöntem bağlantılı dönüşümleri de sayar.

::: example ex:lgi-connected-mappings (Bağlantılı dönüşümler)
Bağlantılı bir dönüşüm, köklü ağaçlardan oluşan tek bir devirdir, yani serisi $C = \log \frac{1}{1 - T}$'dir. $H(w) = -\log(1 - w)$ ve $H'(w) = 1/(1 - w)$ için @eq:lgi-burmann şunu verir:
$$ n! \, [x^n] \, C = (n - 1)! \, [w^{n-1}] \, \frac{e^{nw}}{1 - w} = (n - 1)! \sum_{j=0}^{n-1} \frac{n^j}{j!} . $$
$n = 1, 2, 3, 4$ için bu değerler $1, 3, 17, 142$'dir.
:::

::: theorem thm:lgi-abel (Abel özdeşliği) {lean="none: rests on Lagrange-Bürmann"}
Her $a, b$ sayısı ve $n \ge 0$ için şu eşitlik geçerlidir:
$$ \sum_{k=0}^{n} \binom{n}{k} \, a \, (a + k)^{k-1} \, (b + n - k)^{n-k} = (a + b + n)^n , $$ {#eq:lgi-abel}
burada $k = 0$ terimi $(b + n)^n$'dir.
:::

::: proof
@cor:lgi-mappings gereğince $e^{aT}$ ve $e^{bT}/(1 - T)$ serilerinin katsayıları sırasıyla $x^k/k!$ ve $x^m/m!$ ile çarpılan $a \, (a + k)^{k-1}$ ve $(b + m)^m$'dir. Çarpımları $e^{(a + b) T}/(1 - T)$'dir ve katsayıları $(a + b + n)^n$'dir. İki üstel serinin çarpımı, katsayıları Bölüm 8'deki binom evrişimiyle çarpar ve bu da @eq:lgi-abel eşitliğidir.
:::

$n = 2$ için sol taraf $(b + 2)^2 + 2a \, (b + 1) + a \, (a + 2)$'dir ve bu $(a + b + 2)^2$'ye eşittir. $a = 1$ ve $b = 0$ için sol taraf, $K \subseteq [n]$ üzerindeki bir köklü orman ile diğer etiketlerin bir dönüşümünden oluşan çiftleri sayar. Sağ taraf $[n]$'den $[n + 1]$'e giden dönüşümleri sayar: dönüşüm altında yolu $n + 1$'e ulaşan noktalar, kökleri $n + 1$'e gönderilen ormanı oluşturur. $a, b$ yerine $a/z, b/z$ yazıp $z^n$ ile çarpın. Bu, $\sum_k \binom{n}{k} a \, (a + kz)^{k-1} \bigl(b + (n - k) z\bigr)^{n-k} = (a + b + nz)^n$ verir ve $z = 0$ için bu, binom teoremidir.

## Lambert W fonksiyonu

Köklü etiketli ağaçların $T$ serisi, $w \, e^{-w}$ ifadesinin bileşke tersidir. $w \, e^{w}$ ifadesinin tersi, iki işareti değişmiş aynı seridir.

::: proposition prop:lgi-lambert (Lambert W fonksiyonu) {lean="none: rests on Lagrange inversion"}
Şu seri, $w \, e^w$ ifadesinin bileşke tersidir, yani $W(x) \, e^{W(x)} = x$ eşitliğini sağlar:
$$ W(x) = -T(-x) = \sum_{n \ge 1} (-n)^{n-1} \frac{x^n}{n!} = x - x^2 + \frac{3}{2} x^3 - \frac{8}{3} x^4 + \dots $$ {#eq:lgi-lambert}
:::

::: proof
$y = -x$ için $T(y) = y \, e^{T(y)}$ eşitliğinden $-W(x) = -x \, e^{-W(x)}$ elde ederiz, yani $W e^W = x$. $-T(-x)$ içindeki $x^n$ katsayısı $-(-1)^n n^{n-1}/n! = (-n)^{n-1}/n!$'dir.
:::

$W(x) \, e^{W(x)} = x$ eşitliğini sağlayan $W$ fonksiyonuna **Lambert W fonksiyonu** (Lambert W function) denir. Katsayılarının mutlak değerleri $n^{n-1}/n!$'dir ve Bölüm 11'deki Stirling formülüne göre bunlar $e^n/(\sqrt{2\pi} \, n^{3/2})$ gibi davranır. Bu yüzden seri $\lvert x \rvert \le 1/e$ için yakınsar ve $T = 1$, $T = e^{-1} e^{T}$ denklemini çözdüğü için $T(1/e) = 1$'dir. $n^{-3/2}$ çarpanı, $\psi(w) = w \, e^{-w}$ fonksiyonunun türevinin 0 olduğu $x = 1/e$ noktasındaki bir karekök tekilliğinin işaretidir. Gerçek bir fonksiyon olarak $w \mapsto w \, e^w$, $(-\infty, -1]$ üzerinde azalır, $[-1, \infty)$ üzerinde artar ve en küçük değeri $-1/e$'dir. Bu yüzden $W$ fonksiyonunun $[-1/e, 0)$ üzerinde iki gerçek dalı vardır ve seri, @fig:lgi-lambert içindeki resimde görüldüğü gibi üstteki dalı verir.

::: figure fig:lgi-lambert {fig=d2-lgi-lambert width=0.9}
$W$ fonksiyonunun iki gerçek dalı: $w \ge -1$ için $x = w \, e^w$ eğrisi birinci renkle, $w \le -1$ için ikinci renkle çizilmiştir. Eğriler $(-1/e, -1)$ noktasında buluşur. Kesikli ve noktalı eğriler, @eq:lgi-lambert serisinin $x^4$'e kadar ve $x^{12}$'ye kadar olan toplamlarıdır. Bu eğriler $x = \pm 1/e$ gri çizgilerinin arasında üstteki dalı izler, dışarıda ondan uzaklaşır.
:::

$W$ fonksiyonu birçok denklemi kapalı biçimde çözer. Örneğin $y > 1$ için $y \log y = x$ denkleminin çözümü $y = e^{W(x)} = x/W(x)$'tir. $2^y = 3y$ denklemi, $u = -y \log 2$ ile $u \, e^u = -(\log 2)/3$ olur ve iki gerçek çözümü $W$'nin iki dalından gelir.

::: check chk:lgi-burmann
1. $T = x \, e^T$ için $[x^3] \, e^{2T}$ değerini iki yolla bulun: @cor:lgi-mappings ile ve $T = x + x^2 + \frac{3}{2} x^3 + \dots$ serisinden.
2. @eq:lgi-abel eşitliğini $n = 1$ için kontrol edin.
3. $w \, e^{2w}$ ifadesinin tersinin ilk üç terimini bulun.
:::

---
title: Ne kadar yaygınlar?
source: content/G17-geometric-group-theory/04-hyperbolic-groups/08-hypg-common.md
source_hash: "4bd31cc9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Grup için sonlu bir kompleks

::: definition def:hypg-rips (Rips kompleksi)
$Y$ bir metrik uzay ve $r > 0$ olsun. $P_r(Y)$ ile gösterilen **Rips kompleksi** (Rips complex), köşe kümesi $Y$ olan şu simpleksel komplekstir: $Y$'nin boş olmayan sonlu bir alt kümesi, çapı en çok $r$ ise bir simplekstir.
:::

$\mathbb{Z}^2$ ve $r = 1$ için bu kompleks, her karesinde bir delik olan ızgaradır. Hiperbolik bir grupta her büyük $r$, bütün boyutlardaki bütün delikleri doldurur.

::: theorem thm:hypg-rips (Rips kompleksi büzülebilirdir)
$G$, sonlu bir üreteç kümesi için $\delta$-hiperbolik olsun ve $r \geq 4\delta + 2$ olsun. O zaman $P_r(G)$ büzülebilirdir.
:::

::: proof
$h$, $h \leq \frac r2$ koşulunu sağlayan en büyük tam sayı olsun. O zaman $h \geq 1$ ve $h > \frac r2 - 1 \geq 2\delta$ olur. $Q_n$, köşeleri $B(n)$ içinde olan bütün simplekslerin alt kompleksi olsun. O zaman $Q_h$, yüzleriyle birlikte tek bir simplekstir.

*$1$'e doğru bir itme.* $n > h$ olsun. $|v| = n$ olan her $v \in G$ için $1$'den $v$'ye bir jeodezik seçin ve $v'$, bu jeodezik üzerinde $d(v, v') = h$ olan köşe olsun. İddiamız şudur: $u \in B(n)$ ve $d(u, v) \leq r$ ise $d(u, v') \leq r$ olur. $v'$ noktasının, $[u, v]$ veya $[1, u]$ üzerindeki bir $w$ noktasına uzaklığı en çok $\delta$'dır. Birinci durumda $d(v, w) \geq h - \delta$ ve $d(u, v') \leq r - (h - \delta) + \delta \leq r$ olur. İkinci durumda $|w| \geq n - h - \delta$ ve $d(u, v') \leq n - (n - h - \delta) + \delta = h + 2\delta \leq \frac r2 + 2\delta \leq r$ olur.

$\varphi$, $|v| = n$ olan her $v$'yi $v'$ köşesine, $Q_{n-1}$ alt kompleksinin her köşesini de kendisine göndersin. $\sigma$, $Q_n$ içinde bir simpleks olsun. Bir veya iki kez kullanılan iddia gereğince, $\sigma \cup \varphi(\sigma)$ içindeki herhangi iki köşenin uzaklığı en çok $r$'dir. Öyleyse $\sigma \cup \varphi(\sigma)$ bir simplekstir. Dolayısıyla $\varphi$ simplekseldir ve $x$'ten $\varphi(x)$'e giden doğru parçaları, $Q_n$ içinde özdeşlikten bir $Q_n \to Q_{n-1}$ dönüşümüne bir $\Phi_n$ homotopisi verir. Bu homotopi $Q_{n-1}$ alt kompleksinin noktalarını sabit bırakır.

*Sonsuz çoklukta itme.* $H \colon P_r(G) \times [0, 1] \to P_r(G)$ dönüşümünü şöyle tanımlayın. $n > h$ olmak üzere $Q_n$ içindeki bir nokta, $0 \leq t \leq 2^{-n}$ için olduğu yerde kalır. $m = n, n - 1, \dots, h + 1$ için, $2^{-m}$ anından $2^{-m+1}$ anına kadar $\Phi_m$ ile hareket eder. $2^{-h}$ anından itibaren $Q_h$ içinde kalır. $n$ yerine $n + 1$ alınırsa bu aynı hareketi verir, bu yüzden $H$ iyi tanımlıdır. $H$ her $Q_n \times [0, 1]$ üzerinde süreklidir, bu yüzden @lem:cw-topology ve @lem:htpy-quotient-product gereğince süreklidir. $1$ anında bütün noktalar, büzülebilir olan $Q_h$ simpleksinin içindedir.
:::

::: corollary cor:hypg-finite-complex (Burulmasız hiperbolik gruplar)
$G$, yalnızca $1$'in sonlu mertebeli olduğu hiperbolik bir grup olsun. O zaman temel grubu $G$ olan ve evrensel örtüsü büzülebilir olan sonlu bir CW kompleksi vardır.
:::

::: proof
$G$, $P = P_r(G)$ üzerinde soldan çarpmayla etki eder. $g$ bir $\sigma$ simpleksinin içindeki bir noktayı sabit bırakıyorsa, $g$, $\sigma$'nın sonlu sayıdaki köşesini permüte eder ve $k \geq 1$ olan bir $g^k$ bir $y$ köşesini sabit bırakır. $g^ky = y$ eşitliğinden $g^k = 1$ elde ederiz, dolayısıyla $g = 1$ olur. Etki serbesttir.

$P$'nin barisentrik altbölüntüsünde hiçbir ayrıt aynı boyuttaki iki simpleksin ağırlık merkezlerini birleştirmez. Bu yüzden $g \neq 1$ için bir $b$ köşesinin ve $gb \neq b$ köşesinin açık yıldızları ayrıktır. Bu yıldızlar $P$'yi örter, dolayısıyla bu bir örtü uzayı etkisidir (@def:covr-action). @thm:covr-orbit gereğince $P/G$ bölümünün evrensel örtüsü $P$, temel grubu $G$'dir. Her simpleks, $1$ köşesini içeren bir simplekse taşınabilir ve bunlardan sonlu sayıda vardır. Öyleyse $P/G$ sonlu bir CW kompleksidir.
:::

Burulma varsa etkinin sabit noktaları vardır: $g$ sonlu mertebeliyse ve $r$ büyükse, $\langle g \rangle$ bir simplekstir ve $g$ onun ağırlık merkezini sabit bırakır.

## Çok bağıntı sözcüğü, az bağıntı sözcüğü

Sıradaki sonuçlar ispatsız ifade edilmiştir ve onları kullanmıyoruz.

*Küçük sadeleşme.* $R$, devirli olarak indirgenmiş kelimelerin sonlu bir kümesi olsun. Parça, $R^{\pm}$ kümesinin iki farklı kelimesinin ortak bir başlangıcıdır. $r \in R^{\pm}$ kelimesinin her parçasında $\frac16 \ell(r)$ sayısından az harf varsa, $\langle S \mid R \rangle$ bir Dehn sunumudur ve grup hiperboliktir [@ollivier2005, Kısım I.1]. Cinsi $g$ olan yüzey grubunda bir parçanın bir harfi, bağıntı sözcüğünün ise $4g \geq 8$ harfi vardır.

*Rastgele gruplar.* $m \geq 2$ üreteci ve bir $0 < d < 1$ yoğunluğunu sabit tutalım. Bir $\ell$ uzunluğu için, uzunluğu $\ell$ olan indirgenmiş kelimeler arasından bağımsız ve düzgün dağılımlı olarak $(2m - 1)^{d\ell}$ bağıntı sözcüğü seçin. Bu, yoğunluğu $d$ olan bir rastgele gruptur. Bir özelliğin olasılığı $\ell \to \infty$ için $1$'e yakınsıyorsa, bu özellik yüksek olasılıkla sağlanır. Gromov'un teoremi [@ollivier2005, Kısım I.2] yüksek olasılıkla şunları söyler:

- $d < \frac12$ için grup sonsuz, hiperbolik ve burulmasızdır;
- $d > \frac12$ için grubun bir veya iki elemanı vardır.

@fig:hypg-density daha fazla teorem gösteriyor. $d < \frac15$ için, seçilen bağıntı sözcükleriyle verilen sunum bir Dehn sunumudur, $d > \frac15$ için ise değildir. $d > \frac13$ için ve $3$'ün katı olan $\ell$ uzunlukları için grup, Bölüm 8'de tanımlanan (T) özelliğine sahiptir [@zuk2003; @kotowski2013]. Demek ki bu modelde grupların çoğu hiperboliktir.

::: figure fig:hypg-density {fig=g17-hypg-density width=1.0}
Yoğunluğu $d$ olan bir rastgele grubun yüksek olasılıkla sağlanan özellikleri. Her şerit, bir teoremin yoğunluklarını kapsar. (T) özelliğinin şeridi, $3$'ün katı olan uzunluklar içindir.
:::

*Sonlu bölümler.* Serbest gruplar rezidüel sonludur (Kısım 1.8). Her hiperbolik grup rezidüel sonlu mudur? Bu soru otuz yıldan uzun bir süredir çözülmemiştir. 2026 tarihli üç ön baskı, cevabın hayır olduğunu iddia ediyor. Eylül ayında OpenAI, rezidüel sonlu olmayan burulmasız bir hiperbolik grup verdi [@openai2026e]. Ekim ayında Sandhu ve Thom bunun üzerine çalışarak daha güçlü bir özelliği olan başka bir grup verdi [@sandhuthom2026]. Aralık ayında Lee ve Miasnikov, yeni bir rastgele grup modeliyle rezidüel sonlu olmayan hiperbolik gruplar buldu [@leemiasnikov2026]. Ön baskılar hakem değerlendirmesinden geçmemiştir ve ispatları kontrol etmedik.

::: check chk:hypg-common
1. Üreteci $1$ olan $G = \mathbb{Z}$ için $P_1(G)$ nedir? Bir $r$ tam sayısı için $P_r(G)$ kompleksinin boyutu nedir?
2. Model, $m = 2$, $\ell = 10$ ve $d = \frac12$ için kaç bağıntı sözcüğü seçer? Uzunluğu $10$ olan kaç indirgenmiş kelime vardır?
:::

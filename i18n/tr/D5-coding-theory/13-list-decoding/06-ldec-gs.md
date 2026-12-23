---
title: "Guruswami-Sudan algoritması"
source: content/D5-coding-theory/13-list-decoding/06-ldec-gs.md
source_hash: "e4ec693c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi alınan her noktaya katlılığı $r$ olan bir sıfır koyuyoruz.

::: algorithm alg:ldec-parameters (Bir katlılık için derece ve yarıçap)
1. girdi: $2 \le k \le n$ olan $n$ ve $k$ ve bir $r \ge 1$ katlılığı
2. $D \leftarrow 0$; $N_k(D) \le n r(r + 1)/2$ olduğu sürece: $D \leftarrow D + 1$
3. $t \leftarrow \lfloor D/r \rfloor + 1$, yani $rt > D$ olan en küçük tam sayı
4. çıktı: $D$, $t$ ve $n - t$ yarıçapı
:::

::: lean alg:ldec-parameters
:::

Yarıçap hiçbir zaman negatif değildir. $D' = rn - 1$ için @eq:ldec-count içinde $\ell \ge r$'dir ve $j \le r$ olan terimler en az şunu verir:
$$ \sum_{j=0}^{r} \bigl( rn - (k - 1)j \bigr) = \frac{nr(r + 1)}{2} + \frac{r(r + 1)}{2}(n - k + 1) > \frac{n r (r + 1)}{2} . $$
Demek ki $D \le rn - 1$ ve $t \le n$'dir.

::: algorithm alg:ldec-interpolate (Katlılıkla interpolasyon)
1. girdi: $\alpha_i$ noktaları, bir $y$ kelimesi, $k$, $r$ ve @alg:ldec-parameters ile bulunan $D$
2. ağırlıklı derecesi en çok $D$ olan her $x^i y^j$ tek terimlisi için bir $q_{ij}$ bilinmeyeni alın
3. her $l$ için ve $u + v < r$ olan bütün $u, v \ge 0$ için $Q^{[u,v]}(\alpha_l, y_l) = 0$ denklemini yazın
4. sistemi Gauss yok etme yöntemiyle çözün; çıktı: bir $Q \ne 0$ çözümü
:::

@prop:ldec-hasse-conditions gereğince $nr(r + 1)/2$ denklem vardır ve bilinmeyenler daha çoktur. Demek ki @thm:rank-nullity-maps gereğince bir $Q \ne 0$ çözümü vardır.

::: definition def:ldec-gs (Guruswami-Sudan algoritması) {lean="none: needs the Hasse derivatives of polynomials in two variables, which Mathlib does not have"}
$2 \le k \le n$ ve $r \ge 1$ olsun. $\operatorname{RS}_q[n, k]$ için $r$ katlılığıyla **Guruswami-Sudan algoritması** (Guruswami-Sudan algorithm), @alg:ldec-gs algoritmasıdır.
:::

::: algorithm alg:ldec-gs (Guruswami ve Sudan)
1. girdi: birbirinden farklı $\alpha_1, \dots, \alpha_n$ noktaları, bir $k \ge 2$ boyutu, bir $r \ge 1$ katlılığı ve bir $y$ kelimesi
2. @alg:ldec-parameters ile $D$ ve $t$'yi bulun
3. @alg:ldec-interpolate ile bir $Q \ne 0$ bulun
4. $\deg f < k$ olan ve $y - f(x)$'in $Q$'yu böldüğü bütün $f$'leri @alg:ldec-roth-ruckenstein ile bulun
5. çıktı: bunlardan, en az $t$ tane $i$ indisi için $f(\alpha_i) = y_i$ olan $f$'ler
:::

$r = 1$ için bu, Sudan algoritmasıdır. Verilen bir hata sayısı için hangi $r$ gerekir?

::: proposition prop:ldec-parameters (Yeterince büyük bir katlılık)
$2 \le k \le n$ olsun ve $t \le n$, $t^2 > n(k - 1)$ olan bir pozitif tam sayı olsun. Şöyle yazın:
$$ r = \Bigl\lceil \frac{n(k - 1)}{t^2 - n(k - 1)} \Bigr\rceil , \qquad D = rt - 1 . $$ {#eq:ldec-choice}
O zaman $1 \le r \le n(k - 1)$ ve $N_k(D) > nr(r + 1)/2$'dir.
:::

::: proof
$a = k - 1$ yazın. $t^2 - na$ tam sayısı en az 1'dir, dolayısıyla $1 \le r \le na$'dır. $r(t^2 - na) \ge na$'dan $rt^2 \ge na(r + 1)$ elde ederiz. @eq:ldec-count gereğince
$$ N_k(D) > \frac{(rt)^2}{2a} \ge \frac{r \cdot na(r + 1)}{2a} = \frac{nr(r + 1)}{2} . $$
:::

::: lean prop:ldec-parameters
:::

::: theorem thm:ldec-guruswami-sudan (Guruswami ve Sudan) {lean="none: rests on prop:ldec-hasse-conditions"}
$2 \le k \le n \le q$ olsun.

1. Her $r \ge 1$ ve $y \in \mathbb{F}_q^n$ için Guruswami-Sudan algoritması, derecesi $k$'den küçük olan ve en çok $n - t$ tane $i$ indisi için $f(\alpha_i) \ne y_i$ olan $f$ polinomlarının hepsini döndürür, başka hiçbir şey döndürmez. Bunların sayısı en çok $\deg_y Q \le D/(k - 1)$'dir.
2. $0 \le e < n - \sqrt{n(k - 1)}$ olan her $e$ tam sayısı için, $n - t$ yarıçapının en az $e$ olduğu bir $r \le n(k - 1)$ katlılığı vardır.
3. Bu $r$ ile $\mathbb{F}_q$'daki işlemlerin sayısı en çok, $n$ ve $q$'nun bir polinomudur.
:::

::: proof
*Madde 1.* En çok $n - t$ indis için $f(\alpha_i) \ne y_i$ olsun. O zaman $f$, $y$ ile en az $t$ yerde uyuşur ve $rt > D$'dir. @thm:ldec-multiplicity gereğince $y - f$, $Q$'yu böler, dolayısıyla 4. adım $f$'yi bulur (@thm:ldec-roth-ruckenstein) ve 5. adım onu tutar. 5. adım ötekilerin hepsini atar. $y - f \mid Q$ olan $f$'lerin sayısı, @thm:ldec-sudan teoremindeki gibi, en çok $\deg_y Q$'dur ve $(k - 1)\deg_y Q \le D$'dir.

*Madde 2.* $t_0 = n - e$ olsun. O zaman $t_0 > \sqrt{n(k - 1)}$'dir. @prop:ldec-parameters, $N_k(rt_0 - 1) > nr(r + 1)/2$ olan bir $r \le n(k - 1)$ verir. Demek ki @alg:ldec-parameters içindeki en küçük $D$ için $D \le rt_0 - 1$'dir. O zaman $rt_0 > D$'dir ve $t$ böyle en küçük tam sayı olduğu için $t \le t_0$'dır. Demek ki $n - t \ge e$'dir.

*Madde 3.* $D \le rn$ ve $r \le n(k - 1)$ olduğu için bu, @prop:ldec-cost önermesidir.
:::

Bu teorem bu kitabın dönüm noktasıdır. Yarıçap, yalnızca kod kelimelerini saydığımız @prop:ldec-rs-johnson önermesindekidir. Algoritma onları bulur. Yalnızca en çok $e$ hatalı kelimeler isteniyorsa 5. adımda $t$ yerine $n - e$ kullanın. Yarıçap, $n$ ile bölündüğünde, $R = k/n$ oranı için $1 - \sqrt{R}$'den biraz büyüktür. Bu, bütün $R < 1$ için $(1 - R)/2$'den büyüktür, çünkü fark $(1 - \sqrt{R})^2/2$'dir. @fig:ldec-gs-radius yarıçapın $r$ ile nasıl büyüdüğünü gösterir.

::: figure fig:ldec-gs-radius {fig=d5-ldec-gs-radius width=0.8}
$\operatorname{RS}_{256}[255, 32]$ için, logaritmik ölçekte $r$ katlılığına karşı yarıçap. Tek türlü çözme 111 hatayı düzeltir. Yarıçap $r = 1$ için 144, $r = 27$ için 165 ve $r = 322$ için 166'dır. Üstteki doğru $255 - \sqrt{7905} \approx 166.09$'dur.
:::

::: example ex:ldec-gs-eleven (On altı harfte on bir hata)
$\operatorname{RS}_{16}[16, 2]$ kodu için $16 - \sqrt{16} = 12$'dir, dolayısıyla $e = 11$'e izin vardır. 1 katlılığı $D = 5$, $t = 6$ ve 10 yarıçapını verir. 2 katlılığı 48 denklem verir. $N_2(8) = 45$ ve $N_2(9) = 55$ olduğu için $D = 9$, $t = 5$ ve 11 yarıçapını elde ederiz.

Program rastgele bir ileti gönderir ve 16 harfin 11'ini değiştirir. Böyle 100 çalıştırmada gönderilen polinom her zaman listedeydi. Listenin 61 çalıştırmada bir, 35 çalıştırmada iki ve 4 çalıştırmada üç elemanı vardı.
:::

## Baştaki soruya dönüş

$\operatorname{RS}_{32}[32, 4]$ ve 20 hata için 2 katlılığı yeter. 96 denklem, $N_4(22) = 100$ bilinmeyen ve en çok $\lfloor 22/3 \rfloor = 7$ yanıt vardır. Bir testte program, rastgele bir kod kelimesinin 20 harfini değiştirdi. Berlekamp-Welch algoritması başarısızlık bildirdi. Yeni algoritma bir polinom, gönderilen polinomu döndürdü. $r = 1$ ile 19 hata için ve $r = 3$ ile 21 hata için de aynısı oldu.

## Hangi katlılık alınmalı

@prop:ldec-parameters gerekenden büyüğünü verebilir. $\operatorname{RS}_{256}[255, 32]$ ve $e = 166$ için $r = 495$ verir, oysa $r = 322$ yeter. Son hata en pahalı olandır: 165 hatadan 166 hataya geçerken denklemlerin sayısı 96 390'dan 13 260 765'e çıkar. Bu bölümün programı $r = 322$ için yarıçapı hesaplar, ama bu katlılıkla çözmez.

::: check chk:ldec-gs
1. $n = 5$, $k = 2$ ve $r = 2$ için @alg:ldec-parameters algoritmasını elle çalıştırın. Yarıçap nedir?
2. $\operatorname{RS}_{64}[64, 4]$ için, @thm:ldec-guruswami-sudan teoreminin 2. maddesindeki en büyük $e$ nedir? Tek türlü çözme kaç hatayı düzeltir?
3. $k = 1$ için $y$'nin ağırlıklı derecesi 0 olurdu. $y$ ile en az $t$ yerde uyuşan bütün sabit polinomları nasıl listelersiniz?
:::

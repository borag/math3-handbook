---
title: RSA varsayımı
source: content/C9-cryptography/05-rsa-encryption/03-rsac-assumption.md
source_hash: "3151ce5d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Açık anahtarlı bir şema, herkesin hesaplayabildiği ve bir sırrın sahibi dışında hiç kimsenin geri alamadığı bir dönüşüm gerektirir. Bu kısım bu dönüşüme bir ad verir, RSA'nın dayandığı varsayımı ifade eder ve gizli üssün $N$'nin çarpanları kadar işe yaradığını gösterir.

::: definition def:rsac-trapdoor-permutation (Tuzak kapılı permütasyon)
Şu üç verimli algoritmadan oluşan üçlüye **tuzak kapılı permütasyon** (trapdoor permutation) denir.

- $\mathrm{Gen}$, $1^\lambda$ alır ve bir $(I, \tau)$ ikilisi döndürür. Açık $I$ kısmı, düzgün dağılımlı bir elemanın verimli olarak çekilebildiği sonlu bir $D_I$ kümesini ve $D_I$'nin bir $f_I$ permütasyonunu belirler. Gizli $\tau$ kısmı tuzak kapısıdır.
- $I$ ve $x \in D_I$ verildiğinde $f_I(x)$ değeri verimli olarak hesaplanabilir.
- $\mathrm{Inv}$, $\tau$ ve $y \in D_I$ alır ve $f_I^{-1}(y)$ döndürür.

Permütasyon şu durumda tek yönlüdür: her verimli $\mathcal{A}$ saldırganı için
$$ \Pr\bigl[\mathcal{A}(I, f_I(x)) = x\bigr], \qquad (I, \tau) \leftarrow \mathrm{Gen}(1^\lambda), \ x \leftarrow D_I , $$ {#eq:rsac-one-way}
olasılığı $\lambda$ cinsinden ihmal edilebilirdir.
:::

Saldırganın elinde açık kısım ve düzgün dağılımlı bir noktanın görüntüsü vardır ve noktayı bulmalıdır. Bu, $\mathcal{A}$'nın bir kelime bulması gereken bir oyundur, bu yüzden @def:secd-advantage gereğince avantajı başarı olasılığıdır. Tuzak kapılı bir permütasyon henüz bir şifreleme şeması değildir: rastgele seçimi yoktur ve @prop:rsac-deterministic onu dışlar. @sec:rsac-padding ondan şemalar kurar.

## Carmichael fonksiyonuyla doğru şifre çözme

RSA için açık kısım $I = (N, e)$, dönüşüm $x \mapsto x^e \bmod N$'dir. F1, $ed \equiv 1 \pmod{(p - 1)(q - 1)}$ olduğunda bunun bir permütasyon olduğunu ispatlar. İspat yalnızca $p - 1$ ve $q - 1$'in $ed - 1$'i böldüğünü kullanır. Bu yüzden daha küçük bir $d$ için de işler.

::: lemma lem:rsac-carmichael ($\lambda_C(N)$ ile şifre çözme)
$p \ne q$ asalları için $N = pq$ olsun ve $e, d \ge 1$ tam sayıları $ed \equiv 1 \pmod{\lambda_C(N)}$ denkliğini sağlasın. O zaman her $x$ tam sayısı için $x^{ed} \equiv x \pmod N$ olur. Bu yüzden $x \mapsto x^e$, $\mathbb{Z}/N\mathbb{Z}$'nin tersi $y \mapsto y^d$ olan bir permütasyonudur ve tersinir elemanların $(\mathbb{Z}/N\mathbb{Z})^{\times}$ grubunu kendi üzerine gönderir.
:::

::: proof
@prop:ord-carmichael-formula gereğince $\lambda_C(N) = \operatorname{lcm}(p - 1, q - 1)$'dir, bu yüzden $p - 1$, $ed - 1$'i böler. $k \ge 0$ ile $ed - 1 = k(p - 1)$ yazın. $p \mid x$ ise $x^{ed} \equiv x$'in iki tarafı da $p$ modülünde $0$'dır. Aksi hâlde Fermat'nın küçük teoremi gereğince $x^{p-1} \equiv 1 \pmod p$ ve $x^{ed} = x \cdot (x^{p-1})^k \equiv x \pmod p$ olur. Aynı biçimde $x^{ed} \equiv x \pmod q$ olur ve Çin kalan teoremi (@thm:zn-crt-map) $x^{ed} \equiv x \pmod N$ verir. Demek ki $y \mapsto y^d$, $x \mapsto x^e$'nin hem sol hem sağ tersidir. Tersinir bir elemanın kuvveti tersinirdir, bu yüzden iki dönüşüm de tersinir elemanları tersinir elemanlara gönderir.
:::

Böyle en küçük $d$, $e$'nin $\lambda_C(N)$ modülündeki tersidir ve $\varphi(N)$ modülündeki tersten küçük olabilir. Örnek anahtar için bu ikisi $171\,703$ ve $686\,811$'dir. @lem:rsac-carmichael ve @prop:pc-rsa-correct gereğince ikisi de şifreyi çözer.

::: example ex:rsac-crt-form (Örnek anahtarın Çin kalan biçimi)
@prop:prt-rsa-crt, şifreyi bir büyük kuvvet yerine iki küçük kuvvetle çözer. @eq:rsac-running-key ile verilen örnek anahtar için şunlar geçerlidir:
$$ \begin{aligned} d_p &= 171703 \bmod 1018 = 679, \\ d_q &= 171703 \bmod 1012 = 675, \\ q' &= 1013^{-1} \bmod 1019 = 849 . \end{aligned} $$ {#eq:rsac-crt-key}
$c = 461\,920$ şifreli metni için $c \bmod p = 313$ ve $c \bmod q = 1005$'tir. O zaman $m_1 = 313^{679} \bmod 1019 = 1005$ ve $m_2 = 1005^{675} \bmod 1013 = 1011$ olur. Sonra $849 \cdot 6 = 5094 = 5 \cdot 1019 - 1$ olduğu için $h = 849 \cdot (1005 - 1011) \bmod 1019 = 1$ olur. Demek ki $m = 1011 + 1 \cdot 1013 = 2024$'tür. $d$'nin 18 bitine karşılık iki kuvvetin üsleri yaklaşık 10 bitliktir ve modüllerin uzunluğu yarısı kadardır.
:::

## RSA problemi

RSA'nın saldırganı $N$ ve $e$'yi görür; $p$, $q$ ya da $d$'yi hiç görmez. Anahtarı $\mathrm{GenRSA}$ algoritması yapar. $1^\lambda$ girdisinde, örneğin Miller-Rabin testiyle (@alg:prt-miller-rabin), her biri $\lambda$ bitlik iki farklı $p$ ve $q$ asalı çeker. $N = pq$ alır, $\gcd(e, \lambda_C(N)) = 1$ olan bir $e > 1$ seçer ve genişletilmiş Öklid algoritmasıyla $d = e^{-1} \bmod \lambda_C(N)$'yi hesaplar. $(N, e, d)$ döndürür. $\mathrm{GenRSA}$ o zaman $\gcd(e, p - 1) = \gcd(e, q - 1) = 1$ olan asallar çektiği sürece, $e$ seçimi $e = 3$ ya da $e = 65\,537$ gibi sabit olabilir.

::: definition def:rsac-rsa-problem (RSA problemi)
Bir $\mathcal{A}$ algoritması $(N, e, y)$ alsın; burada $(N, e, d) \leftarrow \mathrm{GenRSA}(1^\lambda)$ ve $y \leftarrow (\mathbb{Z}/N\mathbb{Z})^{\times}$'dir. $x^e \equiv y \pmod N$ olan $x$'i bulma problemine **RSA problemi** (RSA problem) denir. $\mathcal{A}$'nın avantajı, $\mathrm{GenRSA}$'nın, $y$'nin ve $\mathcal{A}$'nın seçimleri üzerinden, cevabının doğru olması olasılığıdır. $\mathrm{GenRSA}$ için **RSA varsayımı** (RSA assumption), her verimli $\mathcal{A}$'nın avantajının ihmal edilebilir olduğunu söyler.
:::

@lem:rsac-carmichael gereğince $x \mapsto x^e$, tersinir elemanların bir permütasyonudur, bu yüzden $x$ tektir ve düzgün dağılır, $y$ de onun görüntüsüdür. @def:rsac-trapdoor-permutation diliyle RSA varsayımı, $D_I = (\mathbb{Z}/N\mathbb{Z})^{\times}$, $f_I(x) = x^e$ ve $\tau = d$ tuzak kapısıyla $\mathrm{GenRSA}$'nın tek yönlü bir tuzak kapılı permütasyon olduğunu söyler. Düzgün dağılımlı bir tersinir eleman verimli olarak çekilebilir: $\{1, \ldots, N - 1\}$ kümesinden $x$ çekin ve $\gcd(x, N) > 1$ ise yeniden çekin. $1, \ldots, N - 1$ sayılarından tam $p + q - 2$ tanesi tersinir değildir, bu yüzden bu $(p + q - 2)/(N - 1) < 1/p + 1/q < 2^{2 - \lambda}$ olasılıkla olur.

$N$'yi çarpanlara ayıran herkes RSA problemini çözer. $p$ ve $q$'dan $\lambda_C(N)$, sonra $d$, sonra $x = y^d$ elde edilir. Karşıtı da doğru mudur? Bunu kimse bilmiyor. $N$'yi çarpanlara ayırmadan RSA problemini çözen hiçbir verimli yöntem bilinmiyor ve böyle her yöntemin çarpanları verdiğinin bir ispatı da bilinmiyor. @sec:rsac-rabin, karşıtın doğru olduğu bir dönüşüm gösterir. Bilinen şey daha zayıf ama yararlıdır: gizli $d$ üssü çarpanları verir.

## Gizli üsten çarpanlar

$d$'nin sızdığını ya da bir kullanıcının eski modül için yeni bir $(e, d)$ ikilisi aldığını varsayalım. Modül başkaları için hâlâ güvenli midir? Hayır. Araç, 1'in karekökleridir. @prop:qres-mod-n-count gereğince $x^2 \equiv 1 \pmod N$ denkliğinin, @fig:rsac-square-roots ile gösterildiği gibi, $(1 + 1)(1 + 1) = 4$ çözümü vardır. Bunların ikisi $\pm 1$'dir. Üçüncü bir $x$ kökü çarpanları verir: $N$, $x^2 - 1 = (x - 1)(x + 1)$'i böler ama iki çarpandan hiçbirini bölmez. Bu yüzden $p$ bir çarpanı, $q$ diğerini böler ve $\gcd(x - 1, N)$, $p$ ya da $q$'dur.

::: figure fig:rsac-square-roots {fig=c9-rsac-square-roots width=0.8}
$N = 1019 \cdot 1013$ modülündeki tersinir elemanlar, iki döngünün çarpımının noktaları olarak; yatayda $x \bmod p$, düşeyde $x \bmod q$ vardır. Karşılıklı kenarlar yapıştırılmıştır, bu yüzden dört köşe birbirine yakındır. 1'in dört karekökü $1 = (1, 1)$, $687\,826 = (1, -1)$, $344\,421 = (-1, 1)$ ve $1\,032\,246 = (-1, -1)$'dir. Ok, @ex:rsac-factor-from-d örneğinin son adımını gösterir: $695\,976 = (-1, 45)$'in karesi $687\,826$'dır.
:::

@alg:rsac-factor-from-d algoritmasının fikri, $N - 1$ yerine $ed - 1$ ile çalıştırılan Miller-Rabin testidir (@alg:prt-miller-rabin). $ed - 1$ sayısı $\lambda_C(N)$'nin bir katıdır, bu yüzden her tersinir $a$ için $a^{ed - 1} \equiv 1$'dir. $ed - 1$'in tek sayı olan $t$ kısmını alın ve 1 ortaya çıkana kadar $a^t$'nin karesini alın. İlk 1'den önceki terim, 1'in bir kareköküdür.

::: algorithm alg:rsac-factor-from-d ($e$ ve $d$'den çarpanlar)
1. girdi: tek sayı olan $p \ne q$ asalları için $N = pq$ ve $ed \equiv 1 \pmod{\lambda_C(N)}$ olan $e, d$
2. $t$ tek sayı olmak üzere $ed - 1 = 2^s t$ yazın
3. tekrarlayın:
4. $\quad$ $a \leftarrow \{2, \ldots, N - 2\}$ çekin ve $g := \gcd(a, N)$ alın
5. $\quad$ $g > 1$ ise: $g$ ve $N/g$ döndürün
6. $\quad$ $x := a^t \bmod N$
7. $\quad$ $i = 1, \ldots, s$ için:
8. $\quad\quad$ $y := x^2 \bmod N$
9. $\quad\quad$ $y = 1$ ve $x \ne 1$ ve $x \ne N - 1$ ise: $g := \gcd(x - 1, N)$ alın ve $g$ ve $N/g$ döndürün
10. $\quad\quad$ $x := y$
:::

::: theorem thm:rsac-factor-from-d (Gizli üs çarpanları verir)
Tek sayı olan $p \ne q$ asalları için $N = pq$ olsun ve $ed \equiv 1 \pmod{\lambda_C(N)}$ olsun. @alg:rsac-factor-from-d döngüsünün her turu $p$ ve $q$'yu en az $\frac12$ olasılıkla döndürür. Bu yüzden tur sayısının beklenen değeri en çok 2'dir ve her tur, $N$ modülünde en çok $2 \log_2 (ed)$ çarpmaya ve iki gcd hesabına mal olur.
:::

::: proof
Bir tur bir şey döndürürse cevap doğrudur: adım 5'te $g$, $N$'nin 1'den ve $N$'den farklı bir bölenidir, bu yüzden $p$ ya da $q$'dur. Adım 9'da $x$, 1'in $\pm 1$'den farklı bir kareköküdür ve @fig:rsac-square-roots öncesindeki argüman gereğince $g$, $p$ ya da $q$'dur.

$a$ tersinir olsun; aksi hâlde adım 5 döndürür. $0 \le i \le s$ için $x_i = a^{2^i t} \bmod N$ olsun. Döngü $x_0, x_1, \ldots$ değerlerini hesaplar ve $x_{i+1} = 1$ olan ilk $i$'de, $x_i \ne \pm 1$ ise döndürür. $o_p$, $a$'nın $p$ modülündeki mertebesi olsun ve $w_p$ tek sayı olmak üzere $o_p = 2^{u_p} w_p$ yazın. $u_q$'yu aynı biçimde tanımlayın. $o_p$ mertebesi, $2^s t$'yi bölen $p - 1$'i böler, bu yüzden $u_p \le s$ ve $w_p \mid t$ olur. Dolayısıyla $x_i \equiv 1 \pmod p$ ancak ve ancak $o_p \mid 2^i t$, yani $i \ge u_p$ ise geçerlidir. Aynısı $q$ için de geçerlidir.

Önce $u_p \ne u_q$, örneğin $u_p < u_q$ olsun. $i = u_q - 1$ alın. O zaman $p$ modülünde ve $q$ modülünde $x_{i+1} \equiv 1$'dir, bu yüzden $x_{i+1} = 1$ olur ve $i$ bu özelliği taşıyan ilk indistir. Ayrıca $x_i \equiv 1 \pmod p$ ve $x_i \not\equiv 1 \pmod q$'dur. Bu yüzden $x_i \ne 1$'dir ve $N - 1 \equiv -1 \not\equiv 1 \pmod p$ olduğu için $x_i \ne N - 1$'dir. Tur adım 9'da döndürür.

Şimdi $u_p = u_q = u$ olsun. $u = 0$ ise $x_0 = 1$'dir ve adım 9 hiçbir zaman $x \ne 1$ görmez. $u \ge 1$ ise $x_{u-1}$'in $p$ modülündeki mertebesi 2'dir. @thm:ord-primitive-p gereğince $p$ modülündeki tersinir elemanlar grubu devirlidir ve mertebesi çift olan devirli bir grubun mertebesi 2 olan tek bir elemanı vardır, burada $-1$. Bu yüzden $p$ modülünde ve $q$ modülünde $x_{u-1} \equiv -1$, dolayısıyla $x_{u-1} = N - 1$ olur. O zaman adım 9 döndürmez. Demek ki tur ancak ve ancak $u_p \ne u_q$ ise başarılı olur.

Geriye $\Pr[u_p = u_q]$'yu sınırlamak kalır. $m_p$ tek sayı olmak üzere $p - 1 = 2^{s_p} m_p$ yazın ve $g$, $p$ modülünde bir ilkel kök olsun. $g^j$ elemanının mertebesi $(p - 1)/\gcd(j, p - 1)$'dir. $j$ tek sayı olduğunda bunun 2-kısmı $2^{s_p}$'dir, bu yüzden $p$ modülündeki tersinir elemanların tam yarısı için $u_p = s_p$'dir. $u_p$'nin diğer değerleri birlikte diğer yarıyı oluşturur, bu yüzden $u_p$'nin hiçbir değerinin olasılığı $\frac12$'den büyük değildir. @thm:zn-crt-map gereğince $N$ modülünde düzgün dağılımlı bir tersinir eleman, $p$ modülünde ve $q$ modülünde düzgün dağılımlı bağımsız tersinir elemanların bir ikilisidir. Bu yüzden $u_q$'nun her sabit değeri için $u_p$'nin bu değeri alması olasılığı en çok $\frac12$'dir ve $\Pr[u_p = u_q] \le \frac12$ olur. Adım 4, ikisi için de $u_p = u_q$ olan $1$ ve $N - 1$ tersinir elemanlarını dışarıda bırakır. $F \le \varphi(N)/2$ tersinir eleman için $u_p = u_q$ ise, adım 4'ten gelen tersinir bir eleman bu özelliği $(F - 2)/(\varphi(N) - 2) \le \frac12$ olasılıkla taşır. $a$ tersinir değilse tur adım 5'te döndürür.

Bir tur, @prop:zn-power-cost gereğince en çok $2 \log_2 t$ çarpmayla $a^t$'yi, sonra en çok $s$ kareyi hesaplar. $2 \log_2 t + s \le 2 \log_2 (ed)$ olduğu için maliyet belirtildiği gibidir. Turlar bağımsız $a$ seçimleri kullanır, bu yüzden tur sayısının dağılımı, ortalaması en çok 2 olan bir geometrik dağılımdır.
:::

::: example ex:rsac-factor-from-d (Örnek anahtar çarpanlarını verir)
Örnek anahtar için $ed - 1 = 515\,108 = 2^2 \cdot 128\,777$'dir, bu yüzden $s = 2$ ve $t = 128\,777$ olur. $a = 2$ ile zincir şudur:
$$ 2^{t} \bmod N = 695976, \qquad 695976^2 \bmod N = 687826, \qquad 687826^2 \bmod N = 1 . $$ {#eq:rsac-chain}
Demek ki $x = 687\,826$, 1'in $\pm 1$'den farklı bir kareköküdür ve $\gcd(687\,825, N) = 1019$, $\gcd(687\,827, N) = 1013$'tür. $a = 6$ tabanı $6^t \bmod N = 344\,421$ ve sonra 1 verir, $\gcd(344\,420, N) = 1013$'tür. $a = 13$ tabanı başarısız olur: $13^t \equiv -1$. $a = 14$ tabanı da $14^t \equiv 1$ ile başarısız olur. Burada $p - 1 = 2 \cdot 509$ ve $q - 1 = 2^2 \cdot 253$'tür, bu yüzden $u_p$, her biri $\frac12$ olasılıkla 0 ya da 1, $u_q$ ise $\frac14, \frac14, \frac12$ olasılıklarıyla 0, 1 ya da 2'dir. Turlar $\frac12 \cdot \frac14 + \frac12 \cdot \frac14 = \frac14$ olasılıkla başarısız olur ve $1\,030\,216$ tersinir elemanın hepsi üzerinden bir sayım tam $257\,554$ başarısızlık, yani dörtte bir verir.
:::

T1 aynı olguyu bir alıştırmaya bırakır (@exr:prt-order-factor). Yukarıdaki ispat, çarpanları $\varphi(N)$ gibi $\lambda_C(N)$'nin herhangi bir katından da verir; @exr:rsac-phi-factoring ise onları $N$ ve $\varphi(N)$'den daha hızlı bir yolla bulur. Demek ki bir modül için $d$'yi bilen bir kullanıcı çarpanları bilir. İki kullanıcı, farklı üslerle bile olsa, bir modülü hiçbir zaman paylaşmamalıdır. @exr:rsac-common-modulus, ortak bir modülün $d$'yi bile gerektirmeyen ikinci bir tehlikesini gösterir.

::: pitfall pit:rsac-key-reuse (Yeni bir üs yeni bir anahtar değildir)
Gizli bir üs sızmış olabilirse aynı $N$ için $e$ ve $d$'yi değiştirmek işe yaramaz. @thm:rsac-factor-from-d gereğince eski $d$, $p$ ve $q$'yu, sonra da her yeni $d$'yi verir. Yeni bir anahtar yeni asallar gerektirir.
:::

::: check chk:rsac-assumption
1. $N = 11 \cdot 23$ için $\lambda_C(N)$'yi ve $e = 3$'ün $\lambda_C(N)$ modülündeki tersini bulun. Bu, $\varphi(N)$ modülündeki tersle aynı mıdır?
2. @alg:rsac-factor-from-d, $a = N - 1$ ile neden her zaman başarısız olur?
3. $N = 3 \cdot 5 \cdot 7$ modülünde 1'in kaç karekökü vardır? $\pm 1$ olmayan ikisini yazın.
:::

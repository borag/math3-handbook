---
title: Çözümler
source: content/C9-cryptography/10-learning-with-errors/solutions.md
source_hash: "e0ce4193"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:latw-opening
1. Evet, çünkü $3 \cdot 5 = 15 \equiv 4 \pmod{11}$'dir. $a + 3b = 5$ ve $3a - 2b = 4$ denklemleri $(5, 4) = 2(1, 3) + (3, -2)$ verir.
2. Evet. Determinantları $4 \cdot 3 - 1 \cdot 1 = 11 = \det L$'dir, bu yüzden @pit:latw-not-basis gereğince bir taban oluştururlar.
3. $D = I$ olduğundan $\mathbb{Z}^n$ kendi dualidir. $2\mathbb{Z}^n$'nin duali $\frac12 \mathbb{Z}^n$'dir.
:::

::: answer chk:latw-minkowski
1. $(2, 0)$ noktasının uzunluğu $2$'dir. $b \ne 0$ olan bir $a(2, 0) + b(1, 3)$ noktasının ikinci bileşeni $3b$'dir, bu yüzden uzunluğu en az $3$'tür; $(1, 3)$ ve $(-1, 3)$ noktalarının uzunluğu ise $\sqrt{10}$'dur. $\lvert b \rvert \ge 2$ olan her noktanın uzunluğu en az $6$'dır. Demek ki $\lambda_1 = 2$ ve $\lambda_2 = \sqrt{10}$'dur.
2. Hayır. O kafes için $\det L = \frac{\sqrt 3}{2}$ ve $\lambda_1 = 1$'dir ve sınır $2\sqrt{\det L/\pi} = 1.0501$'dir, bu yüzden oran $0.9523$'tür. Genel olarak, Lagrange ve Gauss yönteminin verdiği gibi, $\lvert b_1 \rvert = \lambda_1$, $\lvert b_1 \rvert \le \lvert b_2 \rvert$ ve $\lvert \mu_{21} \rvert \le \frac12$ olan bir taban alın. O zaman $\lvert b_2^* \rvert^2 = \lvert b_2 \rvert^2 - \mu_{21}^2 \lvert b_1 \rvert^2 \ge \frac34 \lambda_1^2$'dir, bu yüzden $\det L \ge \frac{\sqrt 3}{2} \lambda_1^2$ olur. Bu, $\lambda_1^2 \le \frac{2}{\sqrt 3} \det L$ verir ve $\frac{2}{\sqrt 3} = 1.155 < \frac4\pi = 1.273$'tür.
3. En yakın nokta tek olsun diye. $L$'nin, $t$'ye uzaklığı en çok $d$ olan iki noktası arasındaki uzaklık en çok $2d < \lambda_1(L)$'dir, bu yüzden bu noktalar aynıdır.
:::

::: answer chk:latw-lll
1. $b_1^* = (2, 0)$, $\mu_{21} = \frac24 = \frac12$ ve $b_2^* = (1, 3) - \frac12 (2, 0) = (0, 3)$'tür. Uzunlukların çarpımı $2 \cdot 3 = 6 = \lvert 2 \cdot 3 - 0 \cdot 1 \rvert$'dir.
2. Birinci taban LLL-indirgenmiştir: $\mu_{21} = 0$ ve $1 \ge \frac34 \cdot 1$'dir. İkincisi değildir, çünkü $\mu_{21} = 1 > \frac12$ büyüklük koşulunu bozar.
3. Burada $b_i^* = b_i$'dir. $i = 2$ adımı $-0.7$'yi $c_2 = -1$'e, $i = 1$ adımı $2.4$'ü $c_1 = 2$'ye yuvarlar. Çıktı $(2, -1)$'dir.
:::

::: answer chk:latw-sis
1. $2 + 5 = 7 \equiv 0$ olduğundan $z = (1, 0, 1)$. $2 + 3 - 5 = 0$ olduğundan $(1, 1, -1)$ bir başkasıdır.
2. $\beta \ge q$ için $(q, 0, \ldots, 0)$ vektörü her $A$ için bir çözümdür ve $A$ hakkında hiçbir şey söylemez.
3. $\Lambda_q^{\perp}(I) = \{ z : z \equiv 0 \pmod q \} = q\mathbb{Z}^n$'dir ve determinantı $q^n$'dir.
:::

::: answer chk:latw-lwe
1. $\langle (4, 9), (3, 3) \rangle = 39 \equiv 6$'dır, bu yüzden $b = 6 + 1 = 7$ olur.
2. $\mathcal{D}$'nin $\varepsilon$ avantajı, düzgün dağılımlı bir sır üzerinden bir ortalamadır. Kaymayla, doğru tahmin için olan grupların sırrı düzgün dağılımlı $s + t$'dir, bu yüzden $\mathcal{D}$ avantajını onlarda gösterir. Kayma olmadan $\mathcal{D}$ yalnızca sabit $s$ sırrını görürdü ve bu, $\mathcal{D}$'nin başarısız olduğu bir sır olabilir.
3. $s$ ve $k$ tam sayı vektörleriyle $y = sA + qk$ yazın. O zaman $Az^{T} \equiv 0$ olduğundan $\langle y, z \rangle = s A z^{T} + q \langle k, z \rangle \equiv 0 \pmod q$ olur.
:::

::: answer chk:latw-regev
1. $u = (20, 7)$ ve $v = 2 + 14 = 16$'dır. O zaman $\langle s, u \rangle = 100 + 77 = 177 \equiv 3$ ve $c = 13$ olur. $13 \ge \frac{29}{4}$ olduğundan çıktı $1$'dir.
2. O zaman $u = Ax^{T}$ en çok $2^m < q^n$ değer alır, bu yüzden düzgün dağılımdan uzaktır ve artık özet sınırı $\frac12$'den büyüktür. $H_\mu^1$'den $H^2$'ye geçiş aksar. Gerçekten de şema o zaman ilke olarak güvensizdir: $u$ genellikle $x$'i belirler ve $2^m$ tane $x$ vektörü üzerinde bir arama önce $x$'i, sonra $v - \langle b, x \rangle$'ten $\mu$'yü bulur.
3. $\frac{q-1}{2}$ değeri $q$ modülünde $0$'dan olabildiğince uzaktır, bu yüzden iki cevabın da toplam hata için yaklaşık $\frac q4$ kadar payı vardır. Bit $1$ olarak kodlansaydı toplam hata $0$ olmak zorunda kalırdı ve o zaman $b$, Gauss yok etmesiyle $s$'yi verirdi.
:::

::: answer chk:latw-gaussian
1. $L = L^* = \mathbb{Z}$ ve $s = 1$ ile @eq:latw-poisson gereğince iki taraf aynı toplamdır, bu yüzden $\rho_1(\mathbb{Z}) = 1 + \rho_1(\mathbb{Z} \setminus \{0\}) = 1 + 0.0864348 = 1.0864348$'dir. Demek ki $D_{\mathbb{Z}, 1}(0) = 1/1.0864348 = 0.920442$'dir.
2. $(2\mathbb{Z})^* = \frac12 \mathbb{Z}$'dir ve $\rho_{1/s}(\frac k2) = e^{-\pi s^2 k^2/4} = \rho_{2/s}(k)$'dir. Demek ki $\rho_{1/s}((2\mathbb{Z})^* \setminus \{0\}) \le \varepsilon$, ancak ve ancak $\rho_{1/(s/2)}(\mathbb{Z} \setminus \{0\}) \le \varepsilon$, yani $s/2 \ge \eta_\varepsilon(\mathbb{Z})$ ise geçerlidir.
3. $L' = \mathbb{Z}$ ve $L = 2\mathbb{Z}$ alın. $\varepsilon/(1 - \varepsilon) \le 0.01$ sınırı $\varepsilon \le \frac{1}{101}$ demektir. Sayısal olarak $\eta_{1/101}(\mathbb{Z}) = 1.29987$'dir, bu yüzden her $s \ge 2 \cdot 1.29987 = 2.59975$ işe yarar.
:::

::: answer chk:latw-worst-case
1. $\alpha q = 65\,537/1024 = 64.001 > 32 = 2\sqrt{256}$'dır. Her adım genişliği $\alpha q/\sqrt n = 4.0001$'e böler.
2. $x_{i+1}$'e uzaklığı en çok $d/q^i$'dir ve $d/q^i \le d < \lambda_1(L^*)/2$'dir. Demek ki @chk:latw-minkowski içindeki üçüncü sorunun cevabındaki gibi, o uzaklık içindeki tek noktadır.
3. @prop:latw-quantum-step nedeniyle Adım 6. BDD algoritmasını girdilerin bir süperpozisyonu üzerinde çalıştırır, sonra kuantum Fourier dönüşümünü uygular; klasik bir bilgisayar bunu bilinen hiçbir yöntemle verimli olarak yapamaz.
:::

::: answer chk:latw-link-n8
1. $(2\mathbb{Z})^* = \frac12 \mathbb{Z}$ ve $\det 2\mathbb{Z} = 2$'dir, bu yüzden $\rho_1(2\mathbb{Z}) = \frac12 \sum_{w \in \frac12 \mathbb{Z}} \rho_1(w) = \frac12 \sum_{k} e^{-\pi k^2/4}$ olur. İki taraf da $1.0000070$'tir.
2. İspat, $\lvert \sum_w \hat f(w) e^{2\pi i \langle w, x \rangle} \rvert$'yi $\sum_w \hat f(w)$ ile sınırlar; bu, her $w$ için $\hat f(w) \ge 0$ olmasını gerektirir. Gauss fonksiyonunun Fourier dönüşümü pozitif bir Gauss fonksiyonudur. Genel bir $f$ için negatif olabilir ve o zaman bir yan küme $L$'den daha çok kütle taşıyabilir.
3. @eq:latw-poisson gereğince $\sum_{w \in L^*} \rho_{1/3}(w) = \frac{\det L}{s^2} \rho_3(L) = \frac{11}{9} \cdot 1.087733 = 1.329451$'dir.
:::

::: answer chk:latw-link-t2
1. $\operatorname{covol}(\Lambda) = \lvert \det B \rvert = 11$'dir. Bir matrisin determinantı devriğininkine eşittir ve $B^{\mathsf T}$'nin sütunları $B$'nin satırlarıdır.
2. $5 \cdot 2 = 10 \equiv -3 \pmod{13}$ olduğundan $(2, -3)$ noktası $L_{13}$'tedir. Uzunluğunun karesi $13 = \det L_{13}$'tür ve kısımdaki argüman gereğince sıfırdan farklı hiçbir nokta daha kısa değildir, çünkü uzunluk karesi $13$'ün pozitif bir katıdır. Demek ki $13 = 2^2 + 3^2$'dir. $(3, 2)$ noktası aynı vektörün dik açıyla döndürülmüşüdür.
3. $\delta = \frac34$ ile yalnızca $\lvert b_1 \rvert^2 \le 2\lambda_1(L_p)^2 = 2p$ olduğunu biliriz. Uzunluğun karesi $p$'nin bir katıdır, bu yüzden $p$ ya da $2p$ olabilir ve $2p$ değeri dışlanmaz.
:::

## Alıştırmalar

::: solution exr:latw-two-bases
İki ikili de $L$'dedir: hepsi $11$ modülünde olmak üzere $14 \equiv 69 = 3 \cdot 23$, $23 \equiv 111 = 3 \cdot 37$, $1 \equiv 12 = 3 \cdot 4$ ve $3 = 3 \cdot 1$'dir. Determinantlar $23 \cdot 23 - 14 \cdot 37 = 11$ ve $4 \cdot 3 - 1 \cdot 1 = 11$'dir. @pit:latw-not-basis gereğince $L$'nin, determinantı $\pm \det L = \pm 11$ olan bağımsız iki vektörü bir taban oluşturur. Demek ki iki ikili de birer tabandır.

$(23, 14) = a(4, 1) + b(1, 3)$ yazın. O zaman $4a + b = 23$ ve $a + 3b = 14$'tür, bu yüzden $a = 5$ ve $b = 3$ olur. Aynı biçimde $(37, 23) = 8(4, 1) + 5(1, 3)$'tür. Demek ki şu geçerlidir:
$$ U = \begin{pmatrix} 5 & 3 \\ 8 & 5 \end{pmatrix}, \qquad \det U = 25 - 24 = 1 . $$
:::

::: solution exr:latw-dual
1. $\det B = -11$'dir ve şu geçerlidir:
$$ D = (B^{-1})^{\mathsf T} = \frac{1}{11} \begin{pmatrix} 2 & 3 \\ 3 & -1 \end{pmatrix} . $$
$(2, 3)$ ve $(3, -1)$ satırları $2 + 9 = 11 \equiv 0$ ve $3 - 3 = 0$ koşullarını sağlar.

2. $J(x, y) = (-y, x)$ dik açıyla döndürme olsun. O zaman $J(1, 3) = (-3, 1)$ ve $J(3, -2) = (2, 3)$'tür. $11$'e bölününce, $d_1$ ve $d_2$, $D$'nin satırları olmak üzere, $-d_2$ ve $d_1$ olurlar. İşaretler bir tabanı değiştirmez, bu yüzden $L^*$'ın bir tabanını oluştururlar.

3. $b_1 = (x_1, y_1)$ ve $b_2 = (x_2, y_2)$, $L$'nin bir tabanı ve $\Delta = x_1 y_2 - y_1 x_2 = \det B$ olsun. O zaman $\langle J b_1, b_1 \rangle = \langle J b_2, b_2 \rangle = 0$, $\langle J b_1, b_2 \rangle = -y_1 x_2 + x_1 y_2 = \Delta$ ve $\langle J b_2, b_1 \rangle = -\Delta$ olur. Demek ki $-J b_2/\Delta$ ve $J b_1/\Delta$ vektörleri, $i = j$ için $\langle d_i, b_j \rangle = 1$, diğer durumlarda $0$ koşulunu sağlar. Bunlar $D$'nin satırlarıdır, bu yüzden $L^*$'ın bir tabanını oluştururlar. $J L/\Delta$ kafesinin tabanı $J b_1/\Delta$, $J b_2/\Delta$'dır, yani sıra ve işaret farkıyla aynı vektörlerdir. $L = -L$ olduğundan $\Delta$'ya ya da $\lvert \Delta \rvert = \det L$'ye bölmek aynı kafesi verir.
:::

::: solution exr:latw-regev-decrypt
$A$'nın sütunları $a_1 = (3, 14)$, $a_2 = (20, 7)$, $a_3 = (9, 25)$, $a_4 = (16, 2)$'dir ve $b = (25, 2, 1, 16)$'dır.

$((23, 21), 12)$ için: $\langle s, u \rangle = 115 + 231 = 346 \equiv 27$'dir, bu yüzden $c = 12 - 27 = -15 \equiv 14$ olur. $14 \ge \frac{29}{4}$ olduğundan bit $1$'dir. Burada $u = a_1 + a_2$'dir, bu yüzden $x = (1, 1, 0, 0)$'dır ve $v = b_1 + b_2 + 14 = 41 \equiv 12$ bununla uyuşur. Toplam hata $E = e_1 + e_2 = 1 - 1 = 0$'dır ve gerçekten de $c = 14 = 0 + \frac{29-1}{2}$'dir.

$((25, 27), 17)$ için: $\langle s, u \rangle = 125 + 297 = 422 \equiv 16$'dır, bu yüzden $c = 1$ ve bit $0$'dır. Burada $u = a_3 + a_4$'tür, bu yüzden $x = (0, 0, 1, 1)$'dir ve $v = b_3 + b_4 = 17$ bununla uyuşur. Toplam hata $E = e_3 + e_4 = 0 + 1 = 1 = c$'dir.
:::

::: solution exr:latw-no-errors
1. Denklemler $5 s_1 + s_2 \equiv 7$ ve $2 s_1 + 8 s_2 \equiv 3$'tür. Birincisi $s_2 \equiv 7 - 5 s_1$ verir. O zaman $2 s_1 + 56 - 40 s_1 \equiv 3$, yani $6 s_1 + 1 \equiv 3$, dolayısıyla $6 s_1 \equiv 2$ olur. $6 \cdot 2 = 12 \equiv 1$ olduğundan $s_1 \equiv 4$ ve $s_2 \equiv 7 - 20 \equiv 9$'dur. Demek ki $s = (4, 9)$'dur.

2. Aynı adımlar $6 s_1 + 48 \equiv 4$ verir, bu yüzden $6 s_1 \equiv 0$, $s_1 = 0$ ve $s_2 = 6$ olur. $(0, 6)$ cevabı $(0, 6) - (4, 9) \equiv (7, 8)$ kadar yanlıştır.

Bunun nedeni ters matristir. $A_0$ iki sütunun matrisi olmak üzere yok etme $b A_0^{-1}$'i hesaplar ve şu geçerlidir:
$$ A_0 = \begin{pmatrix} 5 & 2 \\ 1 & 8 \end{pmatrix}, \qquad A_0^{-1} \equiv \begin{pmatrix} 6 & 4 \\ 2 & 1 \end{pmatrix} \pmod{11} . $$
$e = (-1, 1)$ hataları $s$'ye $e A_0^{-1} \equiv (-4, -3) \equiv (7, 8)$ ekler. $A_0^{-1}$'in elemanları herhangi kalanlardır, bu yüzden $1$ büyüklüğünde bir hata cevabı da herhangi kalanlar kadar kaydırır.
:::

::: solution exr:latw-shortest
$t = (\det L)^{1/n}$ olsun ve $\varepsilon > 0$ için $C_\varepsilon$, $\lvert x_i \rvert \le (1 + \varepsilon) t$ küpü olsun. Küp dışbükey ve simetriktir ve hacmi $(1 + \varepsilon)^n 2^n \det L > 2^n \det L$'dir. Minkowski teoremi gereğince $C_\varepsilon$, $L$'nin sıfırdan farklı bir $v_\varepsilon$ noktasını içerir.

$\varepsilon$'un nedeni teoremdeki kesin eşitsizliktir. $\varepsilon \le 1$ olan bütün $v_\varepsilon$ noktaları, $L$'nin yalnızca sonlu sayıda noktasını içeren $C_1$'dedir (@sec:latw-minkowski). Demek ki sıfırdan farklı bir $v$ noktası, istenildiği kadar küçük $\varepsilon$ değerleri için $v_\varepsilon$'a eşittir. O zaman bütün bu $\varepsilon$ değerleri için $\lvert v_i \rvert \le (1 + \varepsilon) t$'dir, bu yüzden her $i$ için $\lvert v_i \rvert \le t$ olur. Dolayısıyla $\lvert v \rvert \le \sqrt n\, t = \sqrt n\, (\det L)^{1/n}$'dir.
:::

::: solution exr:latw-regev-correct
@eq:latw-regev-dec gereğince $c \equiv E + \mu \frac{q-1}{2} \pmod q$'dur. $\lvert E \rvert < \frac q4 - \frac12 < \frac{q-1}{2}$ olduğuna dikkat edin.

$\mu = 0$ durumu. O zaman $c \equiv E$'dir ve $E$, $c$'nin aralığındadır, bu yüzden $c = E$ ve $\lvert c \rvert < \frac q4$ olur. Çıktı $0$'dır.

$\mu = 1$ ve $E < 0$ durumu. O zaman $E + \frac{q-1}{2}$ aralıktadır, bu yüzden $c = \frac{q-1}{2} - \lvert E \rvert > \frac{q-1}{2} - \frac q4 + \frac12 = \frac q4$ olur. Çıktı $1$'dir.

$\mu = 1$ ve $E \ge 0$ durumu. $E = 0$ için, $q \ge 2$ olduğundan $c = \frac{q-1}{2} \ge \frac q4$'tür. $E \ge 1$ için $E + \frac{q-1}{2}$ sayısı aralığın üstündedir, bu yüzden $c = E + \frac{q-1}{2} - q = E - \frac{q+1}{2}$ ve $\lvert c \rvert = \frac{q+1}{2} - E > \frac{q+1}{2} - \frac q4 = \frac q4 + \frac12$ olur. Çıktı $1$'dir.

Her hata $\{-1, 0, 1\}$ içindeyse $\lvert E \rvert \le m$'dir ve $m < \frac q4 - \frac12$ koşulu verir.

$q = 521$ ve $E = -130$ için, $E < 0$ durumu $c = 260 - 130 = 130$ verir ve $130 < 130.25 = \frac q4$'tür, bu yüzden çıktı $0$'dır. İspat burada başarısız olur, çünkü $\lvert E \rvert = 130 > 129.75 = \frac q4 - \frac12$'dir. Sıkı olan durum negatif durumdur: orada pay $\frac{q-1}{2} - \frac q4 = \frac q4 - \frac12$'dir.
:::

::: solution exr:latw-ajtai-hash
(a) $m > n \log_2 q$, $2^m > q^n$ demektir. O zaman $2^m$ elemanlı bir kümeden $q^n$ elemanlı bir kümeye bir dönüşüm birebir değildir.

(b) $z = x - x'$ olsun. Bileşenleri $\{-1, 0, 1\}$ içindedir, sıfırdan farklıdır ve $Az = Ax - Ax' \equiv 0$'dır. Uzunluğu en çok $\sqrt m$'dir, bu yüzden $\mathrm{SIS}_{n, q, \sqrt m, m}$'yi çözer.

(c) $z_i = 1$ olan yerlerde $x_i = 1$, $z_i = -1$ olan yerlerde $x'_i = 1$ ve diğer bütün bileşenler $0$ olsun. O zaman $x, x' \in \{0, 1\}^m$, $x - x' = z \ne 0$ ve $f_A(x) - f_A(x') = Az \equiv 0$ olur.

$A = (1, 2, 4, 7)$ ve $q = 11$ için, $\emptyset$, $\{1\}$, $\{2\}$, $\{4\}$, $\{7\}$, $\{1, 2\}$, $\{1, 4\}$, $\{1, 7\}$, $\{2, 4\}$, $\{2, 7\}$, $\{4, 7\}$, $\{1, 2, 4\}$, $\{1, 2, 7\}$, $\{1, 4, 7\}$, $\{2, 4, 7\}$, $\{1, 2, 4, 7\}$ alt kümelerinin on altı toplamı $11$ modülünde sırasıyla $0, 1, 2, 4, 7, 3, 5, 8, 6, 9, 0, 7, 10, 1, 2, 3$'tür. @ex:latw-sis içindeki iki ikiliden başka üç ikili daha çakışır: $1$'de $\{1\}$ ile $\{1, 4, 7\}$, $2$'de $\{2\}$ ile $\{2, 4, 7\}$ ve $3$'te $\{1, 2\}$ ile $\{1, 2, 4, 7\}$. Örneğin $x = (1, 0, 0, 0)$ ve $x' = (1, 0, 1, 1)$. Üçünün her biri yine $\pm(0, 0, 1, 1)$ farkını verir.
:::

::: solution exr:latw-transference
@cor:latw-shortest gereğince $\lambda_1(L) \le \sqrt n\, (\det L)^{1/n}$'dir. $L^*$ duali, $\det L^* = 1/\det L$ olan tam ranklı bir kafestir (@sec:latw-opening), bu yüzden $\lambda_1(L^*) \le \sqrt n\, (\det L)^{-1/n}$ de olur. İki sınırı çarpın.

Örnek kafes için $\lambda_1(L) = \sqrt{10}$ ve $\lambda_1(L^*) = \sqrt{10}/11$'dir (@ex:latw-dual), bu yüzden çarpım $\frac{10}{11} = 0.909$'dur; sınır ise $n = 2$'dir.
:::

::: solution exr:latw-primal
(a) $\mathbb{Z}_q^n$'den $\mathbb{Z}_q^m$'ye $s \mapsto sA \bmod q$ dönüşümü doğrusaldır ve $A$'nın $\mathbb{Z}_q$ cismi üzerindeki rankı $n$ olduğundan birebirdir. Demek ki onun görüntüsü olan $\Lambda_q(A)/q\mathbb{Z}^m$'nin $q^n$ elemanı vardır. $\mathbb{Z}^m/q\mathbb{Z}^m$ grubunun $q^m$ elemanı vardır, bu yüzden $\Lambda_q(A)$'nın $\mathbb{Z}^m$ içindeki indeksi $q^{m-n}$'dir. @prop:fab-index-det gereğince bu indeks $\det \Lambda_q(A)$'dır.

(b) $z \in \Lambda_q^{\perp}(A)$ ve $y = sA + qk \in \Lambda_q(A)$ olsun. O zaman $\langle y, z \rangle = s A z^{T} + q\langle k, z \rangle \equiv 0 \pmod q$ olur, bu yüzden $\langle y, z/q \rangle$ bir tam sayıdır ve $\frac1q \Lambda_q^{\perp}(A) \subseteq \Lambda_q(A)^*$'dır. Tersine, $w \in \Lambda_q(A)^*$ olsun. $q e_i \in \Lambda_q(A)$ olduğundan her $q w_i$ bir tam sayıdır, bu yüzden $z = qw \in \mathbb{Z}^m$'dir. $A$'nın her $a$ satırı için $\langle a, z \rangle = q \langle a, w \rangle \equiv 0 \pmod q$'dur, bu yüzden $Az^{T} \equiv 0$ ve $z \in \Lambda_q^{\perp}(A)$ olur.

(c) $b - e \equiv sA \pmod q$'dur, bu yüzden $y = b - e$, $\Lambda_q(A)$'dadır ve $\operatorname{dist}(b, \Lambda_q(A)) \le \lvert b - y \rvert = \lvert e \rvert$ olur. $\lvert e \rvert < \lambda_1/2$ ise $b$, $d = \lvert e \rvert$ ile $\mathrm{BDD}$'nin vaadini sağlar ve en yakın nokta tektir (@sec:latw-minkowski), bu yüzden $y$'dir. $A$'nın $q$ modülünde bağımsız olan $n$ sütununu seçin. $y \equiv sA$'nın bunlara karşılık gelen bileşenleri, matrisi tersinir olan bir sistem oluşturur ve $q$ asalı modülünde Gauss yok etmesi $s$'yi verir.
:::

::: solution exr:latw-regev-numbers
1. Toplam hata $\lvert E \rvert \le m = 20 < \frac{97}{4} - \frac12 = 23.75$ koşulunu sağlar, bu yüzden @prop:latw-regev-correct gereğince her şifre çözme doğrudur. Sınır $\delta = \frac12 \sqrt{97^5/2^{20}} = 45.25$'tir. Her toplam varyasyon uzaklığı en çok $1$'dir, bu yüzden sınır hiçbir şey söylemez.

2. $\frac12 \sqrt{97^5/2^m} \le 2^{-20}$, yani $m \ge 38 + 5 \log_2 97 = 38 + 32.9996 = 70.9996$ gerekir. Demek ki $m = 71$'dir ve $\delta = 9.5353 \cdot 10^{-7} < 2^{-20} = 9.5367 \cdot 10^{-7}$ olur. Güvence $m \le 23$ gerektirir. $\delta < 1$ bile $m > 5 \log_2 97 - 2 = 31.0$ gerektirir. Demek ki hiçbir $m$ ikisini birden vermez.

3. $\log_2 n = 8$'dir, bu yüzden $\alpha = 1/(16 \cdot 64) = 1/1024$ ve $\alpha q = 64.001$ olur; bu, $2\sqrt n = 32$'nin üstündedir. Sonra $(n + 1) \log_2 q = 257 \cdot 16.00002 = 4112.006$'dır, bu yüzden $0$'a yakın $c$ için en küçük $m$ $4113$'tür. Genişlik sınırı $\alpha q \sqrt m = 64.001 \cdot 64.13 = 4104.6$'dır, yani $\frac q4 = 16\,384.25$'in dörtte biridir. Gerçek toplam hata daha küçüktür. Bir şifreli metin, her birinin standart sapması $\alpha q/\sqrt{2\pi} = 25.53$ olan yaklaşık $m/2 = 2056$ hatayı toplar, bu yüzden $E$'nin standart sapması yaklaşık $25.53 \sqrt{2056} = 1158$'dir ve $\frac q4$ yaklaşık $14$ standart sapmadır. Teoremin çarpanı, $n/\alpha = 2^{18}$ ile $\tilde O(n/\alpha)$'dır.
:::

::: solution exr:latw-quadratic-form
1. Kafesin bir noktası için $y = 3x + 11k$'dir, bu yüzden $2x^2 + y^2 \equiv 2x^2 + 9x^2 = 11x^2 \equiv 0 \pmod{11}$ olur.

2. $2x^2 + y^2 < 22$ elipsinin yarı eksenleri $\sqrt{11}$ ve $\sqrt{22}$'dir, bu yüzden alanı $\pi \sqrt{242} = 48.87 > 44 = 4 \det L$'dir. Dışbükey ve simetriktir. Minkowski teoremi gereğince $L$'nin sıfırdan farklı bir $(x, y)$ noktasını içerir. O zaman $0 < 2x^2 + y^2 < 22$'dir ve madde 1 gereğince değer $11$'in bir katıdır, bu yüzden $11$'dir. Örneğin $(1, 3)$.

3. $r^2 \equiv -2 \pmod p$ ve $L_p = \{ (x, y) \in \mathbb{Z}^2 : y \equiv r x \pmod p \}$ olsun; tabanı $(1, r)$, $(0, p)$'dir ve $\det L_p = p$'dir. $L_p$ üzerinde $2x^2 + y^2 \equiv x^2 (2 + r^2) \equiv 0 \pmod p$ olur. $2x^2 + y^2 < 2p$ elipsinin alanı $\pi \sqrt{p \cdot 2p} = \sqrt 2\, \pi p = 4.443 p > 4p$'dir, bu yüzden $L_p$'nin sıfırdan farklı bir noktasını içerir ve madde 2'deki gibi $2x^2 + y^2 = p$ olur.
:::

::: solution exr:latw-babai
$\beta_i = \lvert b_i^* \rvert^2$ yazın. Varsayım, $j \le i$ için $\beta_j \le 2^{i - j} \beta_i$ verir. $v$, $L$'nin $t$'ye en yakın bir noktası olsun, yani $\lvert t - v \rvert = \operatorname{dist}(t, L)$ olsun. $w = v$ ise ispatlanacak bir şey yoktur. Değilse $w = \sum_i c_i b_i$ ve $v = \sum_i a_i b_i$ yazın ve $k$, $c_k \ne a_k$ olan en büyük indis olsun.

Önce, $\lvert t - v \rvert \ge \frac12 \sqrt{\beta_k}$'dir. $u$, @alg:latw-babai algoritmasındaki $u$'nun, $k$ için yapılan adım başladığındaki değeri olsun; o zaman $u = t - \sum_{i > k} c_i b_i$'dir. $\tau = \langle u, b_k^* \rangle/\beta_k$ olsun. Adım, $c_k$'yi $\tau$'ya en yakın tam sayı olarak seçer. $i > k$ için $c_i = a_i$ ve $i < k$ için $b_i \perp b_k^*$ olduğundan $\langle t - v, b_k^* \rangle = (\tau - a_k) \beta_k$ elde ederiz. $a_k \ne c_k$ başka bir tam sayı olduğundan $\lvert \tau - a_k \rvert \ge \frac12$'dir. Cauchy-Schwarz eşitsizliği gereğince $\lvert t - v \rvert \ge \lvert \langle t - v, b_k^* \rangle \rvert/\sqrt{\beta_k} \ge \frac12 \sqrt{\beta_k}$ olur.

İkinci olarak, $t - w$'yi $b_1^*, \ldots, b_n^*$ ortogonal tabanı boyunca ayırın. $w - v$ vektörü $b_1, \ldots, b_k$'nin gerdiği uzaydadır, bu yüzden $i > k$ için $t - w$ ile $t - v$'nin $b_i^*$ boyunca bileşenleri aynıdır. $i \le k$ için @prop:latw-babai (a), bileşenin uzunluğunun karesini $\frac14 \beta_i$ ile sınırlar. Demek ki şu geçerlidir:
$$ \lvert t - w \rvert^2 \le \frac14 \sum_{i \le k} \beta_i + \lvert t - v \rvert^2 \le \frac14 \sum_{i \le k} 2^{k - i} \beta_k + \lvert t - v \rvert^2 = \frac{2^k - 1}{4} \beta_k + \lvert t - v \rvert^2 . $$
Birinci adım gereğince $\beta_k \le 4 \lvert t - v \rvert^2$'dir, bu yüzden $\lvert t - w \rvert^2 \le 2^k \lvert t - v \rvert^2 \le 2^n \lvert t - v \rvert^2$ olur. Karekök alın.
:::

::: solution exr:latw-normal-form
$b_1 = s A_1 + e_1$'den $s = (b_1 - e_1) A_1^{-1}$ elde ederiz. O zaman şu geçerlidir:
$$ b_2 = s A_2 + e_2 = (b_1 - e_1) A_1^{-1} A_2 + e_2 = -(b_1 - e_1) A' + e_2 , $$
Demek ki, hepsi $q$ modülünde olmak üzere, $b' = b_1 A' + b_2 = e_1 A' + e_2$'dir.

$A'$'nün dağılımı. $A_1$'e koşullayın. $A_2$ matrisi düzgün dağılımlıdır ve $A_1$'den ve $e$'den bağımsızdır; $A_2 \mapsto -A_1^{-1} A_2$ ise $\mathbb{Z}_q^{n \times m}$'nin birebir örten bir dönüşümüdür. Demek ki $A'$ düzgün dağılımlıdır ve $e$'den bağımsızdır. Dolayısıyla $(A', b')$, bileşenlerinin dağılımı $\chi$ olan $e_1$ sırrıyla ve $e_2$ hatalarıyla LWE'nin bir örneğidir. $b$ düzgün dağılımlıysa $b_2$ düzgün dağılımlıdır ve $A$'dan ve $b_1$'den bağımsızdır, bu yüzden $b' = b_1 A' + b_2$ düzgün dağılımlıdır.

$(A', b')$'nün kısa $e_1$ sırrını bulan bir çözücü $s = (b_1 - e_1) A_1^{-1}$'i verir. Değişiklik, $(A_1, b_1)$'in $n$ örneğine mal olur. $A_1$ tersinir değilse, ki bunun olasılığı $1/(q - 1)$'den küçüktür, $n$ örnek daha çekin ve yeniden deneyin. $q \ge 3$ için her deneme $(q-2)/(q-1)$'den büyük bir olasılıkla başarılı olur, bu yüzden ortalama $n(q-1)/(q-2)$'den az örnek harcanır. $q = 2$ için bir deneme $\prod_{i \ge 1} (1 - 2^{-i}) > 0.288$ olasılıkla başarılı olur, bu yüzden ortalama $3.5n$'den az örnek harcanır. Önermenin son cümlesi gereğince, yeni örnek için bir karar algoritması eski örneğe de karar verir.
:::

::: solution exr:latw-subset-sum
1. $b = \langle s, a \rangle \bmod q$ olduğundan $\langle s, a \rangle - b = kq$ olan bir $k$ tam sayısı vardır. O zaman şu geçerlidir:
$$ \sum_i s_i (e_i, 0, K a_i) - (0, 1, K b) - k (0, 0, K q) = (s, -1, K(\langle s, a \rangle - b - kq)) = (s, -1, 0) . $$
Uzunluğunun karesi $\lvert s \rvert^2 + 1 \le n + 1$'dir.

2. Bir $y_j$ bileşeni sıfırdan farklıdır ve $\lvert y_j \rvert < q$'dur, bu yüzden $y_j \not\equiv 0$'dır ve $q$ asal olduğundan $y_j$, $q$ modülünde tersinirdir. $a$'nın diğer bileşenleri verildiğinde $y_j a_j$ terimi $\mathbb{Z}_q$ üzerinde düzgün dağılır, bu yüzden $\langle y, a \rangle$ düzgün dağılır ve $1/q$ olasılıkla $0$'dır.

3. $L$'nin bir vektörü, $y \in \mathbb{Z}^n$ ve $t, k \in \mathbb{Z}$ ile $(y, -t, K(\langle y, a \rangle - t b - k q))$ biçimindedir. Son bileşeninin, uygun bir $k$ için $0$ olması, ancak ve ancak $\langle y, a \rangle \equiv t b \equiv t \langle s, a \rangle$, yani $\langle y - ts, a \rangle \equiv 0 \pmod q$ ise mümkündür. Vektörün uzunluğu en çok $R$ olsun, yani $\lvert y_i \rvert \le R$ ve $\lvert t \rvert \le R$ olsun. $y = ts$ ise vektör $t(s, -1, 0)$'dır. Değilse $y' = y - ts$ sıfırdan farklıdır ve $\lvert y'_i \rvert \le 2R < q$'dur; madde 2 gereğince $\langle y', a \rangle \equiv 0$ kötü olayının olasılığı $1/q$'dur. En çok $(2R + 1)^{n+1}$ tane $(y, t)$ ikilisi vardır ve @thm:union-bound gereğince kötü olaylardan en az biri en çok $(2R + 1)^{n+1}/q$ olasılıkla gerçekleşir.

4. Taban matrisi, köşegeni $1, \ldots, 1, Kq$ olan bir üçgensel matris olduğundan kafes tam ranklıdır ve rankı $n + 2$'dir. Madde 1 gereğince $\lambda_1(L) \le \sqrt{n + 1}$'dir, bu yüzden @thm:latw-lll gereğince ilk $b_1$ çıktı vektörü için $\lvert b_1 \rvert \le 2^{(n+1)/2} \sqrt{n+1} = R$ olur. Son bileşeni $K$'nin bir katıdır ve $K > R$'dir, bu yüzden son bileşen $0$'dır. Madde 3 gereğince, en çok $(2R+1)^{n+1}/q$ olasılıklı bir durum dışında, bir $t \ne 0$ tam sayısı için $b_1 = t(s, -1, 0)$'dır. Bir tabanın bir vektörü, bir $y$ kafes vektörünün $\lvert t \rvert \ge 2$ olan bir $t \cdot y$ katı değildir, bu yüzden $t = \pm 1$'dir ve $s$, $\mp b_1$'in ilk $n$ bileşenidir.

Başarısızlık olasılığı $0$'a gider. $2$ tabanındaki logaritması en çok $(n+1) \log_2(2R + 1) - n^2 = \frac{(n+1)^2}{2} + O(n \log n) - n^2$'dir; bu, $n = 10$ için $-9.4$, $n = 30$ için $-312$'dir.
:::

::: solution exr:latw-many-bits
1. $c = v - S u \bmod q$'yu, her bileşeni $[-\frac{q-1}{2}, \frac{q-1}{2}]$ aralığında olacak biçimde hesaplayın ve her bileşeni @def:latw-regev içindeki gibi çözün. Şu geçerlidir:
$$ c = B x^{T} + \mu^{T} \tfrac{q-1}{2} - S A x^{T} = E x^{T} + \mu^{T} \tfrac{q-1}{2} , $$
Bu yüzden $i$ indisli bileşen $\langle E_i, x \rangle + \mu_i \frac{q-1}{2}$'dir; burada $E_i$, $E$'nin $i$ indisli satırıdır. Bu, $(A, B_i)$ anahtarı için @eq:latw-regev-dec formülüdür, bu yüzden @prop:latw-regev-correct gereğince $\lvert \langle E_i, x \rangle \rvert < \frac q4 - \frac12$ olduğunda $\mu_i$ biti doğru çıkar.

2. $\mu \in \{\mu_0, \mu_1\}$'i sabit tutun. $j = 0, \ldots, \ell$ için $H_\mu^j$, $B$'nin ilk $j$ satırının düzgün dağılımlı, diğerlerinin $S_i A + E_i$ olduğu ve şifreli metnin $\mu$'yü şifrelediği dünya olsun. $j = 1, \ldots, \ell$ için $\mathcal{B}_{\mu, j}$ algoritması karar LWE'nin bir $(A, b)$ örneğini alır. $1, \ldots, j - 1$ satırlarını düzgün dağılımlı yapar, $j$ satırına $b$'yi koyar, $j + 1, \ldots, \ell$ satırlarını kendi sırları ve hatalarıyla $S_i A + E_i$ olarak yapar, $\mu$'yü şifreler ve $\mathcal{A}$'yı çalıştırır. $\mathcal{A}$, bir LWE örneğiyle $H_\mu^{j-1}$'i, düzgün dağılımlı bir örnekle $H_\mu^j$'yi görür. $H_\mu^\ell$'de $A$ ile $B$'nin satırlarından oluşan $A'$ matrisi düzgün dağılımlıdır ve $(n + \ell) \times m$ boyutludur; $x \mapsto A' x^{T}$ ailesi de @sec:latw-regev kısmındaki gibi evrenseldir. Demek ki $H_\mu^\ell$'nin, bütün parçaları düzgün dağılımlı olan ve $\mu$'ye bağlı olmayan dünyaya uzaklığı en çok $\delta' = \frac12 \sqrt{q^{n + \ell}/2^m}$'dir. @thm:latw-regev-secure ispatındaki gibi şu elde edilir:
$$ \operatorname{Adv}(\mathcal{A}) \le \sum_{\mu \in \{\mu_0, \mu_1\}} \sum_{j=1}^{\ell} \operatorname{Adv}(\mathcal{B}_{\mu, j}) + 2\delta' . $$

3. $\delta' \le 2^{-20}$, $m \ge 38 + 8 \log_2 521 = 110.2$ demektir, bu yüzden $m = 111$ ve $\delta' = 7.23 \cdot 10^{-7}$ olur. Her bileşenin toplam hatası en çok $111 < 129.75$'tir, bu yüzden şifre çözme her zaman doğrudur.

4. Anahtarda $q$ modülünde $(n + \ell) m$ sayı, bir şifreli metinde $n + \ell$ sayı vardır. Tek bitlik şemanın $\ell$ kopyasıyla anahtarda $\ell (n + 1) m$ sayı, şifreli metinlerde $\ell(n + 1)$ sayı vardır. $n = \ell = 4$ ve $q = 521$ ile bir kopya $m \ge 38 + 5 \log_2 521 = 83.1$ gerektirir, bu yüzden $m = 84$'tür. O zaman anahtarda $4 \cdot 5 \cdot 84 = 1680$ sayıya karşı $8 \cdot 111 = 888$ sayı, bir şifreli metinde $20$ sayıya karşı $8$ sayı vardır. Büyük $\ell$ için kazanç, şifreli metinde $n + 1$'e yakın bir çarpandır.
:::

::: solution exr:latw-search-decision
1. $nq + 1 = 389$ ve $\ln(2 \cdot 389/0.01) = \ln 77\,800 = 11.262$'dir. Demek ki $N = \lceil 32 \cdot 11.262/0.01 \rceil = 36\,039$'dur. Algoritma $\mathcal{D}$'yi $389 N = 14\,019\,171$ kez çalıştırır ve $nqNm = 388 \cdot 36\,039 \cdot 20 = 279\,662\,640$ örnek kullanır.

2. $q$ küçük bir asal, $m$ büyük olsun ve $\mathcal{D}$, $s'_1 = 0$ olan bir $s'$, $b - s'A$'nın her bileşenini $\{-1, 0, 1\}$ içine getirdiğinde $1$ cevabını versin. Düzgün dağılımlı bir sırla LWE örnekleri üzerinde en azından $s_1 = 0$ olduğunda, yani $1/q$ olasılıkla, $1$ cevabını verir. Düzgün dağılımlı örnekler üzerinde ise en çok $q^{n-1} (3/q)^m$ olasılıkla $1$ cevabını verir ve bu çok küçüktür. Demek ki avantajı yaklaşık $1/q$'dur. $t$ olmadan, $s_1 \ne 0$ olan bir sır, $\mathcal{D}$'nin her tahmin için, doğru tahmin için de, düzgün dağılımlı örneklerdeki gibi cevap vermesine yol açar ve hiçbir tahmin geçmez. $t$ ile, doğru tahmin, $\mathcal{D}$'nin avantajını gösterdiği, düzgün dağılımlı $s + t$ sırlı gruplar verir.

3. $g \ne s_1$ adımı başarısız olur. Bu adım, $r(g - s_1)$'in $\mathbb{Z}_{16}$ üzerinde düzgün dağılmasını gerektirir; bu ise yalnızca $g - s_1$ tek sayı olduğunda geçerlidir. $g - s_1$ sıfırdan farklı bir çift sayı ise $r(g - s_1)$, $g - s_1$'in ürettiği, $2$, $4$ ya da $8$ elemanlı alt grup üzerinde düzgün dağılır ve gruplar düzgün dağılımlı değildir. Demek ki yedi yanlış $g = s_1 + 2, s_1 + 4, \ldots, s_1 + 14$ tahmini testi geçebilir. Örneğin $g - s_1 = 8$ için $b'$, bir LWE değeri artı $0$ ya da $8$'dir ve $\mathcal{D}$, $b' \bmod 8$'in LWE'den geldiğini görebilir.
:::

::: solution exr:latw-ajtai
1. $v_i B^{-1}$, sınıfı $a_i$ olan bir tam sayı vektörü olduğundan $Az \equiv 0$, $\sum_i z_i (v_i B^{-1}) \in q\mathbb{Z}^n$ olduğunu söyler. Demek ki $c \in q\mathbb{Z}^n$ ile $\sum_i z_i v_i = cB$'dir; bu, $qL$'dedir ve $w = \frac1q \sum_i z_i v_i$, $L$'dedir. Cauchy-Schwarz eşitsizliği gereğince şu geçerlidir:
$$ \lvert w \rvert \le \frac1q \sum_i \lvert z_i \rvert \lvert v_i \rvert \le \frac1q \lvert z \rvert \sqrt m \max_i \lvert v_i \rvert \le \frac{\beta \sqrt m}{q} \max_i \lvert v_i \rvert . $$

2. $v \mapsto v B^{-1} \bmod q$ dönüşümü $L/qL$'yi $\mathbb{Z}_q^n$ ile özdeşleştirir. $qL \subseteq L$ kafesleri ve $s \ge \eta_\varepsilon(qL) = q\, \eta_\varepsilon(L)$ ile @lem:latw-smoothing (c) gereğince her $a_i$ sütununun düzgün dağılıma uzaklığı en çok $\varepsilon/(1 - \varepsilon)$'dur. $m$ sütun bağımsızdır ve iki çarpım dağılımının toplam varyasyon uzaklığı, @thm:secd-hybrid içindeki gibi bir hibrit argümanla, en çok çarpanların uzaklıklarının toplamıdır. Demek ki $A$'nın düzgün dağılıma uzaklığı en çok $m \varepsilon/(1 - \varepsilon)$'dur ve SIS algoritması yine ihmal edilebilir olmayan bir olasılıkla başarılı olur.

3. $S$'nin izin verdiği en küçük genişlik olan $s = \ell \sqrt{\ln n}$'yi alın. O zaman $\max_i \lvert v_i \rvert \le s \sqrt n = \ell \sqrt{n \ln n}$ olur ve madde 1 $\lvert w \rvert \le \beta \sqrt m\, \ell \sqrt{n \ln n}/q$ verir. Bu, $q \ge 2 \beta \sqrt{m n \ln n}$ olduğunda en çok $\ell/2$'dir; teoremin $p(n)$ polinomu budur.

4. Genişlik hem $s \ge \ell \sqrt{\ln n}$ hem de $s \ge q\, \eta_\varepsilon(L)$ koşulunu sağlamalıdır. $\ell \sqrt{\ln n} \ge q\, \eta_\varepsilon(L)$ olduğu sürece madde 3'ün seçimi işler ve her tur $\ell$'yi yarıya indirir. Turlar ancak $\ell < q\, \eta_\varepsilon(L)/\sqrt{\ln n}$ olduğunda durur. @eq:latw-smoothing-upper gereğince $\eta_\varepsilon(L) \le \sqrt{\ln(2n(1 + 1/\varepsilon))/\pi}\, \lambda_n(L)$'dir; bu, $\varepsilon = 2^{-n}$ için $\sqrt n$ kere bir sabit kere $\lambda_n(L)$'dir. $q = 2\beta \sqrt{mn \ln n}$ ile son $\ell$ en çok $\beta \cdot \mathrm{poly}(n) \cdot \lambda_n(L)$'dir. Bu, $\gamma = \beta \cdot p'(n)$ ile $\mathrm{SIVP}_\gamma$'yı verir.

Yeni $w$ vektörlerinin $0$ olmadığını ve $n$ tanesinin doğrusal bağımsız olduğunu, dolayısıyla $S$'nin yerine geçtiklerini göstermek kalır. Düşünce, SIS algoritmasının yalnızca $A$'yı görmesidir. $a_i$ sınıfı verildiğinde $v_i$ vektörünün dağılımı, bir yan küme üzerindeki ayrık Gauss dağılımı olan $D_{qL + c_i, s}$'dir ve $s \ge q\, \eta_\varepsilon(L)$, $qL$'nin düzleştirme parametresinden küçük değildir. Böyle bir dağılım her yöne yayılmıştır, bu yüzden her $H$ hiperdüzlemi için $w$, pozitif bir sabitle alttan sınırlı bir olasılıkla $H$'nin dışındadır. O zaman turu polinom sayıda yinelemek, yüksek olasılıkla $n$ bağımsız vektör verir. İspatın yapmadığımız parçası budur.
:::

::: solution exr:latw-peikert
1. $x = \sum_i t_i b_i$ yazın; o zaman $x \bmod P = \sum_i (t_i - \lfloor t_i \rfloor) b_i$ ve $u_0 = x - x \bmod P \in M$'dir. $\operatorname{dist}(x, M) \le d$ ise, $M - u_0 = M$ olduğundan, $\operatorname{dist}(x \bmod P, M) \le d$ de olur. Demek ki $\mathcal{O}$, $M$'nin $x \bmod P$'ye en yakın noktası olan $v$'yi döndürür ve $v + u_0$, $x$'e en yakın noktadır. Dolayısıyla $\mathcal{O}'$, $\mathrm{BDD}_d$'yi çözer. $u \in M$ için $x$ ve $x + u$ noktalarının $P$'deki temsilcisi aynıdır, çünkü $P$, $M$'nin her yan kümesinin tek bir noktasını içerir. Demek ki $\mathcal{O}'(x + u) = \mathcal{O}(x \bmod P) + x + u - x \bmod P = \mathcal{O}'(x) + u$ olur. $\mathcal{O}$ rastgele seçimler kullanıyorsa onları sabit tutun; argüman her seçim için geçerlidir.

2. $z$ noktasının $0 \in M$'ye uzaklığı en çok $d$'dir ve $d < \lambda_1(M)/2$'dir. Demek ki $\mathrm{BDD}_d$'nin vaadi sağlanır, en yakın nokta $0$'dır ve $\mathcal{O}'(z) = 0$ olur.

3. $V$, $d$ yarıçaplı yuvarın hacmi olsun. Aynı $V$ hacimli kümeler üzerindeki iki düzgün dağılımın toplam varyasyon uzaklığı $1 - \mathrm{vol}(\text{örtüşme})/V$'dir. $-u/2$'ye uzaklığı en çok $d - \lvert u \rvert/2$ olan bir noktanın, üçgen eşitsizliği gereğince, hem $0$'a hem $-u$'ya uzaklığı en çok $d$'dir. Demek ki örtüşme $d - \lvert u \rvert/2$ yarıçaplı bir yuvar içerir ve $0 \le h \le 1$ için geçerli $(1 - h)^n \ge 1 - nh$ Bernoulli eşitsizliği gereğince uzaklık en çok $1 - (1 - \lvert u \rvert/(2d))^n \le n \lvert u \rvert/(2d)$'dir. ($\lvert u \rvert > 2d$ için sınır $1$'i aşar, bu yüzden her dağılım için geçerlidir.)

4. $p = \Pr[\mathcal{O}'(z) = 0]$ olsun ve $z' = z - u$, $-u$ merkezli yuvarda düzgün dağılımlı olsun. Madde 1 gereğince, ancak ve ancak $\mathcal{O}'(z) = u$ ise $\mathcal{O}'(z') = 0$ olur. $\mathcal{O}'(z) = 0$ ve $\mathcal{O}'(z) = u$ olayları ayrıktır, bu yüzden $p + \Pr[\mathcal{O}'(z') = 0] \le 1$'dir. @prop:secd-tv-optimal ve madde 3 gereğince $\lvert p - \Pr[\mathcal{O}'(z') = 0] \rvert \le n \lvert u \rvert/(2d)$'dir. Toplayınca $2p \le 1 + n \lvert u \rvert/(2d)$ elde edilir ve iddia budur. $\lambda_1(M) \le d/n$ ise $u$'yu en kısa vektör alın: o zaman $p \le \frac12 + \frac14 = \frac34$ olur. $\lambda_1(M) > 2d$ ise madde 2 gereğince $p = 1$'dir. Testi $O(\log(1/\delta))$ kez çalıştırın ve kabul oranını $\frac78$ ile karşılaştırın; @thm:hoeffding gereğince cevap, en çok $\delta$ olasılıklı bir durum dışında doğrudur. Bu, $M$ üzerinde $\mathrm{GapSVP}$'ye $2n$ çarpanıyla karar verir. Vaadin dışında $\mathcal{O}$ herhangi bir cevap verebilir, ama madde 1 yalnızca $\mathcal{O}'$'nün tanımını kullandı, bu yüzden sınır her cevap için geçerlidir.

5. Test, $M = L^*$ üzerinde, $\lambda_1(M)$ ile karşılaştırılabilir bir $d$ uzaklığında bir BDD algoritması gerektirir, bu yüzden $d$, polinom çarpanlar farkıyla, yaklaşık $1/\eta_\varepsilon(L)$ olmalıdır. @prop:latw-bdd-lwe, $D_{L, r}$'nin örneklerinden, $\alpha q/(\sqrt 2\, r)$ uzaklığında bir tane verir. Kuantum adımı olmadan, bu örnekleri yapmanın bilinen yolu $L$'nin bir LLL tabanından başlar. LLL tabanı en kısa tabandan o çarpan kadar uzun olabildiği için bu yol, $\eta_\varepsilon(L)$'nin yaklaşık $2^{n/2}$ katı olan $r$ genişliklerinde işler. Demek ki $\alpha q/r$, ancak $q$ yaklaşık $2^{n/2}/\alpha$ olduğunda $1/\eta_\varepsilon(L)$ mertebesindedir.
:::

::: solution exr:latw-nonce-compute
Go paketini @ex:latw-nonce içindeki eğri üzerinde çalıştırdık: `NonceRate(1021, m, runs, K)`.

1. $K = 256$ için 1000 denemeyle elde edilen oranlar @ex:latw-nonce içindeki tablodur: $m = 4, \ldots, 10$ için $340, 698, 909, 973, 991, 999, 1000$. Oran $m = 7$'de $\%95$'i geçer.

2. Her $m$ için 100 denemeyle (tohum 1021):

| $K$ | $m$ | 3 | 4 | 5 | | | |
|---|---|---|---|---|---|---|---|
| 128 | bulunan anahtarlar | 51 | 95 | 99 | | | |

| $m$ | 8 | 10 | 12 | 14 | 16 | 18 | 20 | 22 | 24 |
|---|---|---|---|---|---|---|---|---|---|
| bulunan anahtarlar, $K = 512$ | 31 | 52 | 73 | 76 | 80 | 85 | 79 | 79 | 84 |

Demek ki $K = 128$ için $4$, $K = 256$ için $7$ imza gerekir. $K = 512$ için oran $m = 16$'ya kadar yaklaşık $\%80$'e çıkar ve sonra orada kalır; $m = 24$'e kadar $\%95$'e hiç ulaşmaz.

3. Verilere uyan yanlış anahtarların $1020 (K/1021)^m$ sayısı, $K = 128$ ve $m = 3, 4, 5$ için $2.0$, $0.25$, $0.03$'tür; $K = 512$ için ise $m = 10$'da $1.0$, $m = 12$'de $0.26$ ve $m = 14$'te $0.06$'dır. $K = 256$ için sayı $m = 5, 6, 7$'de $1.01$, $0.25$ ve $0.06$'dır. $m = 6$'da $1$'in altına düşer, orada oran $1000$'de $909$'dur; $\%95$'e ise ilk kez $m = 7$'de, $1000$'de $973$ ile ulaşılır. $K = 128$ için sayı $m = 4$'te $1$'in altına düşer; orada oran $100$'de $95$'tir, yani hedefin sınırındadır. Demek ki iki durumda da $\%95$'e, bilgi sayımının öngördüğü gibi, sayının $1$'in altında olduğu ilk $m$'de ya da bir imza sonra ulaşılır.

$K = 512$ için $m = 14$'ten sonra engel bu sayı değildir. Engel, gizli vektör ile diğer kısa vektörler arasındaki farktır. Gizli vektörün ilk $m$ bileşeni, $[-M, M]$'de düzgün dağılan $W(k_i - \frac K2)$'dir, bu yüzden $\lvert z \rvert \approx M \sqrt{m/3}$'tür. Bir yuvarın hacmi, boyutu $m + 2$ ve determinantı $(WN)^m M$ olan bir kafesin en kısa vektörünün $\sqrt{(m+2)/(2\pi e)}\, (WN)^{m/(m+2)} M^{1/(m+2)}$'ye yakın olduğunu öngörür. İkisinin oranı büyük $m$ için yaklaşık $WN\sqrt 3/(M \sqrt{2\pi e})$'dir; bu, $K = 128$ için $6.7$, $K = 256$ için $3.3$ ve $K = 512$ için yalnızca $1.7$'dir ve $m$ ile büyümez. $1.7$'lik bir fark, imza sayısı ne olursa olsun, LLL'nin $z$'yi güvenilir biçimde bulması için fazla küçüktür. İmza başına sızan tek bit üzerine saldırılar daha güçlü indirgeme ya da başka yöntemler kullanır.
:::

::: solution exr:latw-lean
Örnek kafesi, matrisi $M = \begin{pmatrix} 1 & 0 \\ -3/11 & 1/11 \end{pmatrix}$ ve $\det M = \frac1{11}$ olan $\varphi(x, y) = (x, (y - 3x)/11)$ doğrusal dönüşümüyle $\mathbb{Z}^2$ üzerine gönderin. $\varphi(C)$ görüntüsü dışbükey ve simetriktir ve hacmi $\frac{1}{11} \mathrm{vol}(C) > 4$'tür. T2'deki gibi $\mathbb{Z}^2$ için Minkowski teoremi, $x \in C$ olmak üzere sıfırdan farklı bir $a = \varphi(x)$ tam sayı noktası verir. O zaman $x = (a_0, 3a_0 + 11 a_1)$, örnek kafesin sıfırdan farklı bir noktasıdır.

```lean
import Mathlib.MeasureTheory.Group.GeometryOfNumbers
import Mathlib.MeasureTheory.Measure.Lebesgue.EqHaar
import Mathlib.Algebra.Module.ZLattice.Basic

open MeasureTheory

theorem minkowski_Z2 (C : Set (Fin 2 → ℝ))
    (hsym : ∀ x ∈ C, -x ∈ C) (hconv : Convex ℝ C)
    (hvol : 4 < volume C) :
    ∃ a : Fin 2 → ℤ, a ≠ 0 ∧ (fun i => (a i : ℝ)) ∈ C := by
  let b := Pi.basisFun ℝ (Fin 2)
  have hfund := ZSpan.isAddFundamentalDomain b volume
  have hcell : volume (ZSpan.fundamentalDomain b) = 1 := by
    rw [ZSpan.fundamentalDomain_pi_basisFun, volume_pi_pi]
    simp
  have hC : volume (ZSpan.fundamentalDomain b) *
      2 ^ Module.finrank ℝ (Fin 2 → ℝ) < volume C := by
    rw [hcell]
    norm_num
    exact hvol
  have : Countable (Submodule.span ℤ (Set.range b)).toAddSubgroup :=
    inferInstanceAs (Countable (Submodule.span ℤ (Set.range b)))
  obtain ⟨x, hx0, hxC⟩ :=
    exists_ne_zero_mem_lattice_of_measure_mul_two_pow_lt_measure
      (L := (Submodule.span ℤ (Set.range b)).toAddSubgroup) hfund hsym hconv hC
  have hx := (b.mem_span_iff_repr_mem ℤ (x : Fin 2 → ℝ)).mp x.2
  choose a ha using hx
  have hax : (fun i => (a i : ℝ)) = (x : Fin 2 → ℝ) := by
    ext i
    simpa [b] using ha i
  refine ⟨a, ?_, hax ▸ hxC⟩
  rintro rfl
  apply hx0
  ext i
  simpa using (congrFun hax i).symm

example (C : Set (Fin 2 → ℝ))
    (hsym : ∀ x ∈ C, -x ∈ C) (hconv : Convex ℝ C)
    (hvol : 44 < volume C) :
    ∃ p : Fin 2 → ℤ, p ≠ 0 ∧ (11 : ℤ) ∣ p 1 - 3 * p 0 ∧
      (fun i => (p i : ℝ)) ∈ C := by
  let M : Matrix (Fin 2) (Fin 2) ℝ := !![1, 0; -3/11, 1/11]
  let φ := Matrix.toLin' M
  have hdet : LinearMap.det φ = 1 / 11 := by
    simp [φ, M, LinearMap.det_toLin', Matrix.det_fin_two_of]
  have hφ0 : ∀ x : Fin 2 → ℝ, φ x 0 = x 0 := by
    intro x
    simp [φ, M, Matrix.mulVec, dotProduct, Fin.sum_univ_two]
  have hφ1 : ∀ x : Fin 2 → ℝ, φ x 1 = (x 1 - 3 * x 0) / 11 := by
    intro x
    simp [φ, M, Matrix.mulVec, dotProduct, Fin.sum_univ_two]
    ring
  have hDsym : ∀ y ∈ φ '' C, -y ∈ φ '' C := by
    rintro _ ⟨x, hx, rfl⟩
    exact ⟨-x, hsym x hx, by simp⟩
  have hDconv : Convex ℝ (φ '' C) := hconv.linear_image φ
  have hDvol : 4 < volume (φ '' C) := by
    rw [MeasureTheory.Measure.addHaar_image_linearMap, hdet]
    have h4 : (4 : ENNReal) = ENNReal.ofReal |1 / 11| * ENNReal.ofReal 44 := by
      rw [← ENNReal.ofReal_mul (abs_nonneg _)]
      norm_num
    rw [h4]
    have h44 : ENNReal.ofReal 44 < volume C := by simpa using hvol
    exact ENNReal.mul_lt_mul_right (by simp) ENNReal.ofReal_ne_top h44
  obtain ⟨a, ha0, x, hxC, hx⟩ := minkowski_Z2 (φ '' C) hDsym hDconv hDvol
  have h0 : x 0 = a 0 := by
    have := congrFun hx 0
    rw [hφ0] at this
    exact this
  have h1 : x 1 = 3 * a 0 + 11 * a 1 := by
    have := congrFun hx 1
    rw [hφ1, h0] at this
    linarith
  refine ⟨![a 0, 3 * a 0 + 11 * a 1], ?_, ?_, ?_⟩
  · intro h
    apply ha0
    have e0 : a 0 = 0 := by simpa using congrFun h 0
    have e1 : a 1 = 0 := by
      have := congrFun h 1
      simp [e0] at this
      exact this
    ext i
    fin_cases i
    · exact e0
    · exact e1
  · simp
  · convert hxC using 1
    ext i
    fin_cases i
    · simp [h0]
    · simp [h1]
```

`minkowski_Z2` teoremi, T2 Bölüm 5'in Lean alıştırmasının çözümüdür. Asıl ispat yalnızca hacmin bir doğrusal dönüşüm altındaki değişimini, `addHaar_image_linearMap`'i ve `ENNReal` aritmetiğini gerektirir.
:::

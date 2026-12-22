---
title: "Modüler formlar"
source: content/T4-elliptic-curves/12-bsd-modularity/04-bsdm-modular.md
source_hash: "a2e9ad2f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$L(E, s)$ neden $\operatorname{Re} s > 3/2$'nin ötesine devam etmelidir? N5'te $\zeta$ için cevap bir teta fonksiyonuydu. Bir eğri için cevap, $\mathbb{H}$ üst yarı düzlemi üzerinde, modüler grubun (@def:ell-modular-group) bir alt grubu altında simetrisi olan bir fonksiyondur.

## Gamma_0(N) grubu

$N \ge 1$ olsun. $\mathrm{SL}_2(\mathbb{Z})$'nin $N$ modülünde $I$'ya denk olan matrisleri, $\mathrm{SL}_2(\mathbb{Z}/N\mathbb{Z})$'ye indirgeme dönüşümünün $\Gamma(N)$ çekirdeğini oluşturur. $\mathrm{SL}_2(\mathbb{Z})$'nin, bir $N$ için $\Gamma(N)$'yi içeren bir alt grubuna **kongrüans alt grubu** (congruence subgroup) denir. Bize gereken şudur:
$$ \Gamma_0(N) = \Bigl\{ \begin{pmatrix} a & b \\ c & d \end{pmatrix} \in \mathrm{SL}_2(\mathbb{Z}) : N \mid c \Bigr\} . $$
Bir çarpımın sol alt elemanı $ca' + dc'$ olduğundan bu bir alt gruptur ve $\Gamma(N)$'yi içerir. $T$ ve $-I$'yı da içerir, ama $N > 1$ iken $S$'yi içermez.

Bir $p$ asalı için $\Gamma_0(p)$'nin $\mathrm{SL}_2(\mathbb{Z})$ içindeki indeksi $p + 1$'dir. Bunu görmek için $\gamma = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$ matrisini $\mathbb{P}^1(\mathbb{F}_p)$ projektif doğrusunun $(c : d)$ noktasına gönderin. $ad - bc = 1$ olması $c$ ile $d$'yi aralarında asal yaptığından nokta tanımlıdır. $\gamma$'nın tersi $\begin{pmatrix} d & -b \\ -c & a \end{pmatrix}$'dır, bu yüzden $\gamma'\gamma^{-1}$'in sol alt elemanı $c'd - d'c$'dir. Bu yüzden $\gamma'\gamma^{-1} \in \Gamma_0(p)$ ancak ve ancak $(c' : d') = (c : d)$ ise sağlanır. Demek ki $\Gamma_0(p)\gamma$ sağ yan kümeleri, görüntü olan noktalara karşılık gelir. Her nokta bir görüntüdür, çünkü aralarında asal bir $(c, d)$ ikilisi $\mathrm{SL}_2(\mathbb{Z})$'nin bir matrisinin alt satırıdır. $\mathbb{P}^1(\mathbb{F}_p)$'nin de $p + 1$ noktası vardır.

$p = 11$ için on iki nokta $(0 : 1)$ ve $-5 \le j \le 5$ için $(1 : j)$'dir.
$$ I \quad \text{ve} \quad ST^j = \begin{pmatrix} 0 & -1 \\ 1 & j \end{pmatrix} , \qquad ST^j\tau = \frac{-1}{\tau + j} , $$
matrislerinin alt satırları bunlardır, bu yüzden on iki yan kümeyi temsil ederler. $F$, $\mathrm{SL}_2(\mathbb{Z})$'nin temel bölgesi olsun (@prop:ell-fundamental-domain). Her $\tau \in \mathbb{H}$, $g \in \mathrm{SL}_2(\mathbb{Z})$ ve $\tau_0 \in F$ olmak üzere $g\tau_0$ biçimindedir. $h \in \Gamma_0(11)$ ve $\gamma_i$ on iki temsilciden biri olmak üzere $g = h\gamma_i$ yazılırsa, $\tau$, $\Gamma_0(11)$ altında $\gamma_i\tau_0$'a denktir. Demek ki
$$ D = F \cup \bigcup_{j = -5}^{5} ST^jF $$
kümesi, $\Gamma_0(11)$'in her yörüngesinden bir nokta içerir. Tersine, $\tau_0, \tau_1$, $F$'nin iç noktaları olsun ve bir $h \in \Gamma_0(11)$ için $h\gamma_i\tau_0 = \gamma_k\tau_1$ olsun. @prop:ell-fundamental-domain gereğince $\tau_0 = \tau_1$ olur ve $F$'nin bir iç noktasını yalnızca $\pm I$ sabit tutar [@diamond2005, Bölüm 2]. Bu yüzden $\gamma_k^{-1}h\gamma_i = \pm I$ olur ve $\gamma_i$, $\gamma_k$ aynı yan kümededir. O zaman $i = k$ olur ve $D$'nin parçaları örtüşmez. @fig:bsdm-upper-half-plane $D$'yi çizer. $D$ gerçek doğruyla yalnızca $0$'da buluşur; bu nokta, $\infty$ ile birlikte, $\Gamma_0(11)$'in sivri uçlarını oluşturur.

::: figure fig:bsdm-upper-half-plane {fig=t4-bsdm-upper-half-plane width=0.9}
$\Gamma_0(11)$'in $\mathbb{H}$ içindeki bir temel bölgesi. 12 parçanın birleşimidir: $\mathrm{SL}_2(\mathbb{Z})$'nin daha koyu boyanmış $F$ temel bölgesi ve $-5 \le j \le 5$ için $0$ sivri ucuna doğru sıkışan 11 görüntüsü $ST^jF$. $F$ parçası yukarıda $\infty$ sivri ucuna kadar uzanır ve $\operatorname{Im} \tau = 1.75$'e kadar çizilmiştir. $0$'daki beyaz disk, dışarıda bırakılan parçanın görüntüsüdür.
:::

## Modüler formlar ve sivri formlar

$\gamma = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$ ve $\mathbb{H}$ üzerinde bir $f$ fonksiyonu için $j(\gamma, \tau) = c\tau + d$ yazarız.

::: definition def:bsdm-modular-form (Ağırlığı 2 olan modüler form)
$N \ge 1$ olsun. $\Gamma_0(N)$ için ağırlığı 2 olan bir **modüler form** (modular form), $\mathbb{H}$ üzerinde şu koşulları sağlayan bir holomorf $f$ fonksiyonudur:

(a) her $\gamma \in \Gamma_0(N)$ ve $\tau \in \mathbb{H}$ için $f(\gamma\tau) = j(\gamma, \tau)^2 f(\tau)$ olur;

(b) her $\gamma \in \mathrm{SL}_2(\mathbb{Z})$ için $j(\gamma, \tau)^{-2}f(\gamma\tau)$ fonksiyonu $\operatorname{Im}\tau \ge 1$ üzerinde sınırlıdır.

Bunlar bir $M_2(\Gamma_0(N))$ karmaşık vektör uzayı oluşturur.
:::

\(b) koşulu $f$'yi her sivri ucun yakınında denetler: $\gamma$, $\infty$'u $\gamma\infty = a/c$ sivri ucuna taşır, bu yüzden $\infty$ yakınındaki $j(\gamma, \tau)^{-2}f(\gamma\tau)$, $a/c$ yakınındaki $f$'yi betimler. $T \in \Gamma_0(N)$ ve $j(T, \tau) = 1$ olduğundan (a) koşulu $f(\tau + 1) = f(\tau)$ verir. $q = e^{2\pi i\tau}$ alın; bu, $\mathbb{H}$'yi $0 < |q| < 1$ delinmiş diski üzerine dönüştürür ve $\tau$ ile $\tau + 1$'i özdeşleştirir. Demek ki delinmiş disk üzerinde holomorf bir $\tilde{f}$ fonksiyonu için $f(\tau) = \tilde{f}(q)$ olur. $\gamma = I$ ile (b) gereğince $\tilde{f}$, $q = 0$ yakınında sınırlıdır ve N5'teki, kaldırılabilir tekil noktalar hakkındaki Riemann teoremi onu 0'a genişletir. Taylor serisi $q$-açılımını verir:
$$ f(\tau) = \sum_{n \ge 0} b_n q^n , $$ {#eq:bsdm-q-expansion}
bu açılım her $\tau \in \mathbb{H}$ için yakınsar.

::: definition def:bsdm-cusp-form (Ağırlığı 2 olan sivri form)
$\Gamma_0(N)$ için ağırlığı 2 olan bir **sivri form** (cusp form), her $\gamma \in \mathrm{SL}_2(\mathbb{Z})$ için $\operatorname{Im}\tau \to \infty$ iken $j(\gamma, \tau)^{-2}f(\gamma\tau) \to 0$ olan bir $f$ modüler formudur. Bunlar $M_2(\Gamma_0(N))$'nin bir $S_2(\Gamma_0(N))$ alt uzayını oluşturur.
:::

$\gamma = I$ ile koşul $b_0 = 0$ olduğunu söyler, öteki $\gamma$'lar da aynı koşulu öteki sivri uçlarda verir. Uzaylar sonlu boyutludur ve iki olguyu kaynaktan alıyoruz [@diamond2005, Bölüm 3]:
$$ S_2(\Gamma_0(N)) = 0 \quad \text{şu değerler için: } 1 \le N \le 10 , \qquad \dim S_2(\Gamma_0(11)) = 1 . $$ {#eq:bsdm-small-levels}
Kısım 12.5'in hatırlattığı gibi, boyut, $\Gamma_0(N)$'den kurulan bir Riemann yüzeyinin cinsidir.

## Düzeyi 11 olan form

$S_2(\Gamma_0(11))$ uzayını geren form şudur:
$$ f_{11}(\tau) = q\prod_{n \ge 1}(1 - q^n)^2(1 - q^{11n})^2 = \sum_{n \ge 1} b_n q^n , $$ {#eq:bsdm-f11}
bu form, Dedekind'in eta fonksiyonunun $\tau$ ve $11\tau$'daki değerlerinden kurulur [@diamond2005, Bölüm 3]. Bunu kaynaktan alıyoruz. Çarpanları açmak tam sayı katsayılar verir ve ilk yirmisi $1, -2, -1, 2, 1, 2, -2, 0, -2, -2, 1, -2, 4, 4, -1, -4, -2, 4, 0, 2$'dir.

Elle hesaplarsak, $q^2$'nin katsayısı $q \cdot (-2q)$'dan, yani $(1 - q)^2 = 1 - 2q + q^2$ ifadesinin derecesi 1 olan teriminden gelir, bu yüzden $b_2 = -2$ olur. $q^3$'ün katsayısı, $(1 - q)^2(1 - q^2)^2$ içinde $q^2$'nin katsayısıdır; bu da $1 - 2 = -1$'dir. Şimdi 11a3'ün, yani $y^2 + y = x^3 - x^2$ eğrisinin noktalarını sayın. 2 modülünde sağ taraf $x = 0$ ve $x = 1$'de $0$'dır ve $y^2 + y = 0$ denkleminin kökleri $0$ ve $1$'dir, bu yüzden $O$ ile birlikte 5 nokta vardır ve $a_2 = 3 - 5 = -2$ olur. 3 modülünde sağ taraf $x = 0, 1, 2$'de $0$, $0$, $1$ olur. İlk ikisinin her biri iki $y$ değeri verir ve $y^2 + y = 1$ denkleminin kökü yoktur, çünkü diskriminantı $5 \equiv 2$ bir kare değildir. Demek ki 5 nokta vardır ve $a_3 = 4 - 5 = -1$ olur. Katsayılar uyuşur.

::: proposition prop:bsdm-level-11 (Kondüktörü 11 olan eğri ve düzeyi 11 olan form)
$E$, katsayıları $a_n$ olan $y^2 + y = x^3 - x^2$ eğrisi olsun ve $b_n$, @eq:bsdm-f11 formunun katsayıları olsun. O zaman $1 \le n < 100$ için $b_n = a_n$ olur.
:::

::: proof
Bu, tam sayılarla yapılan sonlu bir hesaptır. @eq:bsdm-f11 çarpımını $q^{100}$ modülünde açın; bunun için yalnızca $n \le 99$ olan çarpanlar gerekir. $a_p$'yi bulmak için $E$'nin her $p < 100$ asalı modülündeki noktalarını sayın; Kısım 12.2'deki parçalanan indirgemeden $a_{11} = 1$ olur. Sonra $n < 100$ için $a_n$'leri @prop:bsdm-local-factor ve çarpımsallıkla kurun. `examples/T4/lseries` paketinin `TestLevelEleven` testi iki listeyi karşılaştırır ve eşit bulur.
:::

@fig:bsdm-q-expansion asallardaki uyuşmayı gösterir. Bütün $n$'ler için eşitlik, Kısım 12.5'teki modülerlik teoreminin $N = 11$ durumudur. Bu eşitlik, aşağıdaki Eichler-Shimura kuruluşu sayesinde çok daha önceden biliniyordu.

::: figure fig:bsdm-q-expansion {fig=t4-bsdm-q-expansion width=0.9}
25 tane $p < 100$ asalı için, düzeyi 11 olan sivri formun $b_p$ katsayıları (sütunlar) ve $y^2 + y = x^3 - x^2$ eğrisinin $a_p = p + 1 - N_p$ sayıları (noktalar). $a_{11} = 1$ dahil, her asalda uyuşurlar. Gri eğriler $\pm 2\sqrt{p}$'dir.
:::

## Formlardan eğrilere ve geriye

$f_{11}$'in katsayıları çarpımsaldır. Hecke, $S_2(\Gamma_0(N))$ üzerinde $T_n$ operatörlerini tanımladı; $b_1 = 1$ olan bir ortak özvektörün katsayıları çarpımsaldır ve @prop:bsdm-local-factor içindeki özyinelemeyi sağlar. Daha düşük bir düzeyden gelmeyen böyle bir özforma *yeni form* denir. Eichler ve Shimura, katsayıları tam sayı olan bir $f \in S_2(\Gamma_0(N))$ yeni formunun, her $p \nmid N$ asalı için $a_p(E_f) = b_p$ olan, $\mathbb{Q}$ üzerinde bir $E_f$ eliptik eğrisi verdiğini ispatladı. Kondüktörünün $N$ olduğu ve bütün $p$'ler için $a_p(E_f) = b_p$ olduğu sonucu Igusa ve Carayol'a aittir [@diamond2005, Bölüm 8]. Bu eğri, $\Gamma_0(N)$'nin Riemann yüzeyinin bir bölüm yüzeyidir.

Demek ki formlar eğri verir ve Kısım 12.5 öteki yöne gider. $E$ eğrisinin kondüktörü $N$ olmak üzere, düzeyi $N$ olan ve bütün $n$'ler için $a_n = b_n$ eşitliğini sağlayan bir $f$ yeni formu varsa $E$'ye *modüler* denir.

Modüler bir eğri için fonksiyonel denklem, $\Gamma_0(N)$'yi normalleyen $\tau \mapsto -1/(N\tau)$ dönüşümünden gelir. Bir yeni form, bir $\varepsilon = \pm 1$ işaretiyle
$$ f\Bigl(\frac{-1}{N\tau}\Bigr) = \varepsilon N\tau^2 f(\tau) $$ {#eq:bsdm-fricke}
eşitliğini sağlar [@diamond2005, Bölüm 5]. $t > 0$ olmak üzere $\tau = it/\sqrt{N}$ alın. O zaman $-1/(N\tau) = i/(t\sqrt{N})$ ve $N\tau^2 = -t^2$ olur. $f(it/\sqrt{N}) = \sum b_n e^{-2\pi nt/\sqrt{N}}$ fonksiyonu Kısım 12.2'deki $g(t)$ teta serisidir ve @eq:bsdm-fricke, $g(1/t) = -\varepsilon\,t^2 g(t)$ olur. Bu, $w = -\varepsilon$ ile @eq:bsdm-theta-identity eşitliğidir. Hecke'nin Kısım 12.2'deki akıl yürütmesi gereğince @thm:bsdm-continuation modülerlikten çıkar. 37a için $S_2(\Gamma_0(37))$'nin boyutu 2'dir ve katsayıları 37a'nın $a_n$'leri olan bir yeni form içerir [@cremona1997].

::: check chk:bsdm-modular
1. $\begin{pmatrix} 3 & 1 \\ 11 & 4 \end{pmatrix}$, $\Gamma_0(11)$ içinde midir? $I$ ya da $ST^j$ yan küme temsilcilerinden hangisi $\begin{pmatrix} 2 & 1 \\ 3 & 2 \end{pmatrix}$ ile aynı yan kümededir?
2. $\Gamma_0(37)$'nin $\mathrm{SL}_2(\mathbb{Z})$ içindeki indeksi nedir?
3. Yukarıdaki yirmi katsayıyı kullanarak $b_4 = b_2^2 - 2$ ve $b_6 = b_2b_3$ olduğunu kontrol edin.
:::

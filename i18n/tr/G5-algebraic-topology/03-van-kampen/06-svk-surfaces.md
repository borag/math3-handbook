---
title: "Yüzeyler ve düğümler"
source: content/G5-algebraic-topology/03-van-kampen/06-svk-surfaces.md
source_hash: "2012a31d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu cildin altı uzayı artık ulaşılabilir durumdadır. Bu kısım, kelimelerle verilen kapalı yüzeylerin gruplarını hesaplar ve onları değişmelileştirmeleriyle birbirinden ayırır. Sonra uzaydaki iki eğriye döner: yuvarlak bir çember ve yonca düğümü.

## Yüzey kelimeleri

Sınırında bir kelime olan bir çokgen, G1'deki gibi yapıştırılır (@fig:spq-gluing-words). Kenarları, işaretli bir köşeden başlayarak saat yönünün tersine bir kez dolaşarak okuruz ve aynı harfi taşıyan kenarları okları örtüşecek biçimde yapıştırırız. Bütün köşeler tek bir sınıfa düştüğünde, @lem:svk-polygon yapıştırılmış çokgeni tek diskli bir buket yapar ve @thm:svk-attach-cell onun grubunu verir: her harf için bir üreteç ve tek bir bağıntı, yani kelimenin kendisi. @fig:svk-surface-words içindeki kelimeler, Bölüm 8'in kullandığı listedir.

::: figure fig:svk-surface-words {fig=g5-svk-surface-words width=1}
Kelimeleriyle birlikte dört çokgen; kelimeler işaretli köşeden başlayarak saat yönünün tersine okunur. (a) Simit, $a b a^{-1} b^{-1}$. (b) Projektif düzlem, $a a$ ile disk: her sınır noktası karşısındaki noktaya yapıştırılır. (c) Klein şişesi, $a b a b^{-1}$. (d) Cinsi $2$ olan yüzey, $a_1 b_1 a_1^{-1} b_1^{-1} a_2 b_2 a_2^{-1} b_2^{-1}$ ile sekizgen. Her çokgende bütün köşeler tek bir noktaya yapıştırılır.
:::

::: proposition prop:svk-surfaces (Yüzeylerin grupları) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
Şu çokgenler bütün köşelerini tek bir noktaya yapıştırır ve yapıştırılmış uzayların grupları gösterildiği gibidir.

1. $T^2$ simidi, $a b a^{-1} b^{-1}$ ile kare: $\langle a, b \mid a b a^{-1} b^{-1} \rangle \cong \mathbb{Z}^2$.
2. $\mathbb{R}P^2$ projektif düzlemi, $a a$ ile disk: $\langle a \mid a^2 \rangle \cong \mathbb{Z}/2$.
3. $K$ Klein şişesi, $a b a b^{-1}$ ile kare: $\langle a, b \mid a b a b^{-1} \rangle$.
4. Cinsi $g \ge 1$ olan $M_g$ yüzeyi, $4g$ kenarlı ve $a_1 b_1 a_1^{-1} b_1^{-1} \cdots a_g b_g a_g^{-1} b_g^{-1}$ kelimeli çokgen: $2g$ üreteci $a_1, b_1, \dots, a_g, b_g$ ve tek bağıntısı $[a_1, b_1] \cdots [a_g, b_g]$ olan grup; burada $[a, b] = a b a^{-1} b^{-1}$'dir.
5. $h \ge 1$ için $N_h$ yüzeyi, $2h$ kenarlı ve $a_1 a_1 a_2 a_2 \cdots a_h a_h$ kelimeli çokgen: $\langle a_1, \dots, a_h \mid a_1^2 a_2^2 \cdots a_h^2 \rangle$.
:::

::: proof
@lem:svk-polygon ve @thm:svk-attach-cell gereğince, buketin $F(S)$ grubuyla (@prop:svk-wedge), köşelerin tek bir sınıf oluşturduğunu kontrol etmek yeter. Köşeleri okuma sırasıyla $v_0, v_1, \dots$ diye numaralayın. $x$ harfli bir kenar $v_{i-1}$'den $v_i$'ye gider, $x^{-1}$'li bir kenarın oku ise $v_i$'den $v_{i-1}$'e bakar. Aynı harfli iki kenarı yapıştırmak, iki başlangıçlarını ve iki bitişlerini yapıştırır.

$v_0, \dots, v_4$ köşeleri üzerindeki bir $a b a^{-1} b^{-1}$ bloğunda $a$ kenarları $v_0$'ı $v_3$'e ve $v_1$'i $v_2$'ye, $b$ kenarları $v_1$'i $v_4$'e ve $v_2$'yi $v_3$'e yapıştırır. Demek ki beş köşenin hepsi tek bir sınıftadır. $M_g$'nin blokları uç köşelerini paylaşır, bu yüzden $M_g$'nin bütün köşeleri tek bir sınıftadır ve $M_1 = T^2$, 1. durumdur. $v_0, v_1, v_2$ üzerindeki bir $a a$ bloğunda iki kenar $v_0$'ı $v_1$'e ve $v_1$'i $v_2$'ye yapıştırır; bu 5. durumu tamamlar. İkinci durum $N_1$'dir, yani iki $a a$ kenarı olan disktir. Burada ikinci kenar, birincinin $z \mapsto -z$ altındaki görüntüsüdür, dolayısıyla sınırın her $z$ noktası $-z$'ye yapıştırılır ve bu, G1'in ve Bölüm 1'in projektif düzlemidir. $v_0, \dots, v_4 = v_0$ üzerindeki $a b a b^{-1}$ için $a$ kenarları $v_0$'ı $v_2$'ye ve $v_1$'i $v_3$'e, $b$ kenarları $v_1$'i $v_4 = v_0$'a ve $v_2$'yi $v_3$'e yapıştırır. Demek ki dört köşenin hepsi tek bir sınıftadır. 1. durumdaki $\mathbb{Z}^2$ grubu @ex:svk-torus-cell örneğidir.
:::

$a b a b^{-1}$ kelimesi, G1'in $a b a^{-1} b$ kelimesinin, $a$ ve $b$ adları yer değiştirilerek başka bir köşeden okunmuş hâlidir, dolayısıyla ikisi de Klein şişesini verir. İkinci durum G2'nin sorusunu karara bağlar: projektif düzlemin grubu $\mathbb{Z}/2$'dir. $\mathbb{R}P^2$'nin bir doğrusu boyunca bir kez giden bir ilmek bir noktaya büzülemez, ama iki kez giden ilmek büzülebilir. $N_h$ yüzeyleri Klein şişesini de içerir: @exr:svk-klein-mobius, $a a b b$ kelimeli $N_2$'nin grubunun $K$'nin grubuyla aynı olduğunu gösterir ve Bölüm 5, $N_2$'nin $K$'ye homeomorf olduğunu gösterir. O bölüm her kapalı yüzeyin $S^2$, $M_g$ ya da $N_h$'den biri olduğunu da ispatlar.

Küre, $a a^{-1}$ kelimesiyle disktir. İki köşesi birbirine yapıştırılmaz, bu yüzden @lem:svk-polygon uygulanamaz. Yapıştırılmış sınır, büzülebilir olan bir yaydır ve grup aşikârdır (@prop:fgrp-sphere).

## Projektif düzlemin karesi hakkında bir uyarı

G1 ve Bölüm 1, $\mathbb{R}P^2$'yi $a b a b$ kelimesiyle kare olarak da verir. $\langle a, b \mid a b a b \rangle$ diye okumak çekicidir, ama bu grup yanlıştır. $c = a b$ alın. O zaman grup $\langle a, c \mid c^2 \rangle \cong \mathbb{Z} \ast \mathbb{Z}/2$'dir ve sonsuzdur. Hata şudur: @lem:svk-polygon bütün köşelerin tek bir sınıfta olmasını gerektirir, $a b a b$ ile karenin ise, Bölüm 1'in bulduğu gibi, iki sınıfı vardır. $a$ kenarları sol alt $v_0$ köşesini sağ üst $v_2$ köşesine, $b$ kenarları $v_1$'i $v_3$'e yapıştırır.

@lem:svk-polygon ispatı, buketin yerine yapıştırılmış sınır konduğunda yine geçerlidir. Burada yapıştırılmış sınır, iki köşesi $[v_0] = \{ v_0, v_2 \}$ ve $[v_1] = \{ v_1, v_3 \}$ olan, $[v_0]$'dan $[v_1]$'e bir $a$ ayrıtı ve $[v_1]$'den $[v_0]$'a bir $b$ ayrıtı bulunan bir çizgedir. Bu bir çemberdir. Maksimal ağaç olarak $a$ ayrıtını alın. @thm:svk-graph-free gereğince grubu, $c = [a \cdot b]$'nin ürettiği $\mathbb{Z}$'dir. Disk, $a b a b$'nin ilmeği boyunca yapıştırılmıştır ve bu $c^2$'dir. Demek ki @thm:svk-attach-cell, olması gerektiği gibi $\langle c \mid c^2 \rangle \cong \mathbb{Z}/2$ verir. Genel olarak, kelimeyi okumadan önce yapıştırılmış sınırın bir maksimal ağacını çökertin.

## Yüzeyleri birbirinden ayırmak

@prop:svk-surfaces önermesindeki gruplar sunumlarla verilir ve iki sunumun aynı grubu verip vermediğine karar vermek genel olarak zordur. Değişmelileştirmelerini karşılaştırmak ise kolaydır. Bir $r$ kelimesi ve bir $s$ harfi için $e_s(r)$ üs toplamı, $r$'deki $s$ üslerinin toplamıdır. Demek ki $e_a(a b a b^{-1}) = 2$ ve $e_b(a b a b^{-1}) = 0$'dır.

::: lemma lem:svk-abelianize (Bir sunumun değişmelileştirmesi) {lean="none: Mathlib has presented groups and the abelianization, but not the abelianization of a presentation"}
$G = \langle S \mid R \rangle$ olsun. O zaman $G / G'$ değişmelileştirmesi $\mathbb{Z}^S / L$'ye izomorftur; burada $L$, $r \in R$ için $(e_s(r))_{s \in S}$ vektörlerinin ürettiği alt gruptur.
:::

::: proof
İki grup da değişmelidir ve her değişmeli $A$ grubuna giden homomorfizmalarının, bileşkeye uyan bir biçimde aynı olduğunu gösteririz. Bir $G/G' \to A$ homomorfizması, bir $G \to A$ homomorfizmasıdır (@prop:hom-abelianization). Von Dyck teoremi (@thm:pres-dyck) gereğince bu, $F(S)$'ye genişlemesi her $r \in R$'yi birim elemana gönderen bir $f \colon S \to A$ dönüşümüdür. $A$ değişmeli olduğundan genişleme, toplamsal yazılışla, $r$'yi $\sum_s e_s(r) f(s)$'ye gönderir. Bir $\mathbb{Z}^S / L \to A$ homomorfizması da her $r \in R$ için $\sum_s e_s(r) f(s) = 0$ olan bir $f \colon S \to A$ dönüşümüdür. $A$'yı sırayla iki grubun her biri olarak alın. Birim dönüşümlerden gelen dönüşümler, harflerin sınıflarını sabit tuttuklarından, birbirinin tersi olan izomorfizmalardır.
:::

Sonlu $S$ ve $R$ için üs toplamlarını, her bağıntı için bir satırı ve her harf için bir sütunu olan bir matris olarak yazın. @thm:fab-smith gereğince onu, köşegeni $d_1 \mid d_2 \mid \dots \mid d_\ell$, $d_i > 0$ olan Smith biçimine getiren tersinir tam sayı matrisleri vardır. O zaman değişmelileştirme $\mathbb{Z}^{|S| - \ell} \oplus \mathbb{Z}/d_1 \oplus \dots \oplus \mathbb{Z}/d_\ell$'dir; @ex:fab-structure örneğindeki gibi $\mathbb{Z}/1$ terimleri düşer.

::: algorithm alg:svk-abelianize (Sonlu bir sunumun değişmelileştirmesi)
1. girdi: sonlu bir $\langle s_1, \dots, s_n \mid r_1, \dots, r_m \rangle$ sunumu
2. $i$. satırında ve $j$. sütununda $e_{s_j}(r_i)$ elemanı olan $m \times n$ matrisini kurun
3. matrisi $\mathbb{Z}$ üzerinde satır ve sütun işlemleriyle Smith biçimine getirin
4. $d_1, \dots, d_\ell$ sıfırdan farklı köşegen elemanları olsun
5. $n - \ell$ rankını ve $d_i > 1$ olan $d_i$ burulma katsayılarını döndürün
:::

`examples/G5/freegroup/freegroup.go` dosyasındaki `Abelianize` fonksiyonu bu algoritmayı izler. Bağıntı sözcüklerini karakter dizileri olarak alır; küçük harf bir üreteci, büyük harf onun tersini gösterir, yani `abaB`, $a b a b^{-1}$'dir. Testleri sonraki sonucun dört grubunu kontrol eder. Klein şişesi $1$ rankını ve $2$ burulmasını, simit $2$ rankını, cinsi $2$ olan yüzey $4$ rankını ve $\langle x, y \mid x^2 y^{-3} \rangle$ grubu $1$ rankını verir.

::: corollary cor:svk-abelianization-distinguishes (Yüzeyler farklıdır) {lean="none: the proof needs the groups of the surfaces, which this library has not stated yet"}
$S^2$, $M_g$ ve $N_h$'nin gruplarının değişmelileştirmeleri sırayla şunlardır:
$$ 0, \qquad \mathbb{Z}^{2g}, \qquad \mathbb{Z}^{h-1} \oplus \mathbb{Z}/2 . $$
Demek ki $S^2$, $g \ge 1$ için $M_g$ ve $h \ge 1$ için $N_h$ uzaylarından hiçbir ikisinin homotopi tipi aynı değildir ve hiçbir ikisi homeomorf değildir. Özellikle $T^2$, $\mathbb{R}P^2$, $K$ ve $S^2$ birbirinden farklıdır.
:::

::: proof
$M_g$ için her harf her işaretle bir kez geçer, dolayısıyla üs matrisi sıfır satırıdır, $\ell = 0$'dır ve rank $2g$'dir. $N_h$ için matris $(2, 2, \dots, 2)$ satırıdır. $(2, 0, \dots, 0)$ elde etmek için birinci sütunu ötekilerden çıkarın; demek ki $\ell = 1$, $d_1 = 2$ ve rank $h - 1$'dir. @thm:fab-structure gereğince rank ve $d_i$'ler grubu izomorfizma farkıyla belirler ve grup tarafından belirlenir, dolayısıyla listelenen gruplardan hiçbir ikisi izomorf değildir. $K$ yüzeyinin matrisi $(2, 0)$'dır ve değişmelileştirmesi $N_2$'ninkiyle aynıdır. İzomorf grupların değişmelileştirmeleri izomorftur. Bir homotopi denkliği grupların bir izomorfizmasını indükler (@thm:fgrp-homotopy-invariance) ve bir homeomorfizma bir homotopi denkliğidir.
:::

Değişmelileştirme her şeyi görmez. $g \ge 2$ için $M_g$'nin grubu değişmeli değildir, çünkü ondan $F_2$ üzerine bir homomorfizma vardır (@exr:svk-genus-onto-free), ama değişmelileştirmesi değişmelidir. Sonraki örnek, değişmelileştirmesi $\mathbb{Z}$ olan ama $\mathbb{Z}$ olmayan bir grup verir: @fig:svk-trefoil içindeki yonca düğümünün grubu.

## Uzayda iki eğri

::: figure fig:svk-trefoil {fig=g5-svk-trefoil width=0.95}
Bir simit üzerinde yonca düğümü. (a) Üzerine yonca düğümü çizilmiş, yukarıdan görülen simit. Düğüm eksenin çevresinde iki kez, kesikli çizilen $C_2$ orta çemberinin çevresinde üç kez dolanır. Gölgeli halka, $C_2$'nin çevresindeki $T_2$ dolu simididir; $S^3$'ün geri kalanı, $\infty$ üzerinden kapanan $C_1$ ekseniyle birlikte, öteki dolu simit olan $T_1$'dir. (b) Kare olarak simit: $k$ düğümü, eğimi $3/2$ olan doğrudur; kesikli $k'$ doğrusu onun yanında gider ve ondan uzak kalır.
:::

$S^3$'ü $\mathbb{C}^2$'deki birim küre olarak, yani $|z|^2 + |w|^2 = 1$ olan $(z, w)$ noktaları olarak düşünün. $p_\infty = (0, i)$ olsun. $p_\infty$'dan stereografik izdüşüm şudur:
$$ \sigma(x_1, x_2, x_3, x_4) = \frac{(x_1, x_2, x_3)}{1 - x_4}, \qquad z = x_1 + i x_2, \quad w = x_3 + i x_4 , $$
bu, $S^3 \setminus \{ p_\infty \}$'dan $\mathbb{R}^3$ üzerine bir homeomorfizmadır. İspat @prop:tmap-stereographic ispatıdır; ters dönüşüm $y \mapsto (2y, |y|^2 - 1) / (|y|^2 + 1)$'dir. $C_1 = \{ z = 0 \}$ ve $C_2 = \{ w = 0 \}$ çemberleri $S^3$'ü iki dolu simide ayırır: $C_1$'in çevresinde $T_1 = \{ |z| \le |w| \}$ ve $C_2$'nin çevresinde $T_2 = \{ |z| \ge |w| \}$. Bunlar $T = \{ |z| = |w| = 1/\sqrt{2} \}$ simidinde kesişir. $\sigma$ dönüşümü $C_2$'yi $x_3 = 0$ düzlemindeki birim çembere, $p_\infty$'dan geçen $C_1$'i ise $x_3$ eksenine gönderir.

Bir nokta çıkarmak bu tümleyenlerin grubunu değiştirmez. $O$, $S^3$'ün yol bağlantılı açık bir alt kümesi ve $p \in O$ olsun. $O$'da $p$ çevresindeki küçük bir $B$ açık yuvarı, $\mathbb{R}^3$'teki açık bir yuvara homeomorftur. Demek ki $B \setminus \{ p \}$ yol bağlantılıdır, homotopi tipi $S^2$'ninkidir ve basit bağlantılıdır (@prop:htpy-punctured-space, @prop:fgrp-sphere). $O \setminus \{ p \}$ kümesi de yol bağlantılıdır. $O \setminus \{ p \}$'nin iki noktası arasında $O$'da bir yol alın. Yolun $p$'de olduğu anlar kompakt bir küme oluşturur ve bu küme, $B$'nin ters görüntüsünün sonlu sayıda bileşeniyle örtülür. Böyle her bileşende, bu anları içeren ve uçları $B \setminus \{ p \}$'ye giden kapalı bir aralık alın. Bu aralıkta yolun yerine, $B \setminus \{ p \}$'de uçları aynı olan bir yol koyun. Şimdi @thm:svk-van-kampen teoremini, taban noktası $B \setminus \{ p \}$'de olmak üzere $O \setminus \{ p \}$ ve $B$'ye uygulayın. Hem $\pi_1(B)$ hem $\pi_1(B \setminus \{ p \})$ aşikârdır, dolayısıyla $\pi_1(O \setminus \{ p \}) \cong \pi_1(O)$ olur.

::: proposition prop:svk-circle-complement (Bir çemberin tümleyeni) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
$\mathbb{R}^3$'te yuvarlak bir çemberin tümleyeninin grubu $\mathbb{Z}$'dir.
:::

::: proof
$\mathbb{R}^3$'ün bir benzerlik dönüşümü çemberi $\sigma(C_2)$'ye taşır, dolayısıyla tümleyen $S^3 \setminus (C_2 \cup \{ p_\infty \})$'a homeomorftur. Yukarıdaki açıklama gereğince grubu, $w \neq 0$ olan noktalardan oluşan $S^3 \setminus C_2$'nin grubudur. $H_t(z, w) = ((1 - t) z, w) / |((1 - t) z, w)|$ homotopisi $w \neq 0$'ı korur, $C_1$'i sabit tutar ve $C_1$ üzerinde biter. Demek ki $S^3 \setminus C_2$'nin $C_1$ çemberi üzerine bir deformasyon retraksiyonudur ve grup $\mathbb{Z}$'dir (@thm:fgrp-circle).
:::

Bir üreteç, parmaktaki bir yüzük gibi, çemberin çevresinde bir kez dolanan küçük bir ilmektir. @exr:svk-two-lines bir çember yerine iki doğru çıkarır. Şimdi $k$, $T$ üzerindeki $\theta \mapsto (e^{2 i \theta}, e^{3 i \theta}) / \sqrt{2}$ eğrisi olsun. $\mathbb{R}^3$'teki $\sigma(k)$ görüntüsü, @fig:svk-trefoil içindeki yonca düğümüdür.

::: proposition prop:svk-trefoil (Yonca düğümünün grubu) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
$k$ yonca düğümünün $S^3$'teki tümleyeninin ve $\sigma(k)$'nin $\mathbb{R}^3$'teki tümleyeninin grubu $\langle x, y \mid x^2 = y^3 \rangle$'tür.
:::

::: proof
$p_\infty$ noktası $k$ üzerinde değildir, bu yüzden yukarıdaki açıklama gereğince iki tümleyenin grubu aynıdır. $\rho = |z|^2$ yazın; böylece $T$, $\rho = \frac12$ kümesidir. $z \neq 0$ ve $w \neq 0$ olan bir nokta için $\operatorname{pr}(z, w) = (z / |z|, w / |w|) / \sqrt{2}$, noktanın $T$'ye, $z$ ve $w$'nin açılarını koruyan izdüşümü olsun. Şunları tanımlayın:
$$ W = \{ |\rho - \tfrac12| < \tfrac14, \ \operatorname{pr}(z, w) \notin k \}, \quad U = \{ \rho < \tfrac12 \} \cup W, \quad V = \{ \rho > \tfrac12 \} \cup W . $$
Bu kümeler açıktır, $U \cup V = S^3 \setminus k$ ve $U \cap V = W$'dir.

Önceki ispattaki $H_t$ homotopisi $z$'yi küçültür ve $z$ ile $w$'nin açılarını korur. $W$'nin $\rho > \frac12$ olan bir noktası $T$'yi, $k$ üzerinde olmayan izdüşümünde geçer, dolayısıyla $H_t$, $U$'yu $U$'nun içine gönderir. Demek ki $U$'nun $C_1$ üzerine bir deformasyon retraksiyonudur. Aynı biçimde $w$'yi küçültmek $V$'nin $C_2$ üzerine bir deformasyon retraksiyonunu verir. $\rho$'yu izdüşüm boyunca $\frac12$'ye taşımak $W$'nin $T \setminus k$ üzerine bir deformasyon retraksiyonunu verir. $z$ ve $w$'nin $(\theta_1, \theta_2)$ açılarıyla $T$ simidi $\mathbb{R}^2 / (2 \pi \mathbb{Z})^2$'dir. Determinantı $1$ olan $\left(\begin{smallmatrix} 2 & 1 \\ 3 & 2 \end{smallmatrix}\right)$ matrisli $(u, v) \mapsto (2u + v, 3u + 2v)$ doğrusal dönüşümü, $T$'nin $v = 0$ doğrusunu $k$'ye gönderen bir homeomorfizmasını verir. Demek ki $T \setminus k$ açık bir dairesel halkadır ve orta çemberi, $v = \pi$ doğrusunun görüntüsü olan $k'$'dür: $\theta \mapsto (-e^{2 i \theta}, e^{3 i \theta}) / \sqrt{2}$ eğrisi. Böylece $U$, $V$ ve $W$ yol bağlantılıdır ve grupları, $x = C_1$, $y = C_2$ çemberlerinin ve $k'$ ilmeğinin ürettiği $\mathbb{Z}$'dir.

Taban noktasını $k'$ üzerinde alın. $U$'nun retraksiyonu $k'$'yü, $C_1$'in çevresinde üç kez dolanan $\theta \mapsto (0, e^{3 i \theta})$ ilmeğine gönderir. Demek ki, taban noktasının izlediği yol boyunca taban noktası değişiminden sonra, $k'$, $\pi_1(U)$'da $x^3$'tür. Aynı biçimde $k'$, $\pi_1(V)$'de $y^2$'dir. @thm:svk-van-kampen ve @prop:svk-amalgam-presentation gereğince grup $\langle x, y \mid x^3 = y^2 \rangle$'dir. $x$ ve $y$ adlarının yerini değiştirin.
:::

@ex:svk-amalgam-23 gereğince bu gruptan $S_3$ üzerine bir homomorfizma vardır, dolayısıyla grup değişmeli değildir ve özellikle $\mathbb{Z}$ değildir. Demek ki $\mathbb{R}^3$'ün hiçbir homeomorfizması yonca düğümünü yuvarlak bir çembere götürmez: yonca düğümü düğümlüdür. Değişmelileştirmesi $\mathbb{Z}$'dir, çünkü $(2, -3)$ üs matrisinin Smith biçimi $(1, 0)$'dır. Demek ki değişmelileştirme tek başına düğümü göremez.

::: check chk:svk-surfaces
1. $a b c a^{-1} b^{-1} c^{-1}$ kelimesiyle altıgenin bütün köşeleri tek bir sınıfa mı düşer? Yapıştırılmış altıgenin grubunu ve bu grubun değişmelileştirmesini bulun.
2. @prop:svk-surfaces listesindeki hangi yüzeyin değişmelileştirmesi $\mathbb{Z}^3 \oplus \mathbb{Z}/2$'dir?
3. $\operatorname{pr}$ izdüşümü neden $W$'nin bir noktasını $k$ üzerine taşımaz?
:::

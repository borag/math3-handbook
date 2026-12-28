---
title: İyi ve kötü tabanlar
source: content/C9-cryptography/10-learning-with-errors/01-latw-opening.md
source_hash: "490de563"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kesim II'nin her açık anahtarlı sistemi şu iki problemden birine dayanır: bir tam sayıyı çarpanlarına ayırmak ya da bir grupta bir ayrık logaritma bulmak. Shor algoritmasını [@shor1997] çalıştıran bir kuantum bilgisayar iki problemi de polinom zamanda çözer. Yararlı boyutta böyle bir makineyi henüz hiç kimse yapmadı. Ama birinin bugün kaydettiği bir mesajın şifresi yirmi yıl sonra çözülebilir, bu yüzden farklı bir probleme dayanan bir şifreye ihtiyacımız var. Bu şifre neye dayanabilir?

Bu bölüm bir cevap verir: bir kafesteki kısa vektörlere. Problemler eskidir, sayı teorisinden gelirler ve onlar için bilinen en iyi algoritmalar, klasik de olsa kuantum da olsa, üstel süre gerektirir. Bölümün sürprizi Regev'in bir teoremidir. Bu teorem, kafes problemleri en kötü durumda, verilen bir boyuttaki bütün kafesler göz önüne alındığında zorsa, rastgele örnekler üzerine kurulan bir şifrenin güvenli olduğunu söyler.

## Kafesler ve tabanları

::: definition def:latw-lattice (Kafes)
$b_1, \ldots, b_k$, $\mathbb{R}^n$'de doğrusal bağımsız vektörler olsun. Bunların tam sayı katsayılı bileşimlerinin oluşturduğu şu küme
$$ L = \{ a_1 b_1 + \cdots + a_k b_k : a_1, \ldots, a_k \in \mathbb{Z} \} $$ {#eq:latw-lattice}
rankı $k$ olan bir kafestir ve $b_1, \ldots, b_k$, $L$'nin bir tabanıdır. Tabanı, satırları $b_1, \ldots, b_k$ olan $k \times n$ boyutlu $B$ matrisi olarak yazarız, böylece $L = \{ aB : a \in \mathbb{Z}^k \}$ olur. $k = n$ olduğunda kafes tam ranklıdır. O zaman determinantı $\det L = \lvert \det B \rvert$'dir.
:::

Bir kafes, $\mathbb{R}^n$'nin toplama altında bir alt grubudur. $\mathbb{Z}^n$ tam sayı vektörleri, standart tabanla birlikte, en basit kafesi oluşturur. Bu bölümün kafeslerinin çoğu tam ranklıdır ve $\mathbb{Z}^n$'nin içindedir. Aşağıdaki @prop:latw-bases gereğince determinant tabana bağlı değildir.

$\mathbb{R}$ üzerinde doğrusal bağımsızlık tanımın bir parçasıdır ve önemlidir. $\mathbb{R}$'de $1$ ve $\sqrt 2$ sayıları $\mathbb{Q}$ üzerinde bağımsızdır, ama $\mathbb{R}$ üzerinde değildir. Tam sayı katsayılı $a + b\sqrt 2$ bileşimleri $0$'a istenildiği kadar yaklaşır: $(\sqrt 2 - 1)^j$ kuvvetleri böyle bileşimlerdir ve $0$'a yakınsarlar. Bu yüzden $\mathbb{Z} + \sqrt 2\, \mathbb{Z}$ grubu bir kafes değildir. Bir kafeste ise farklı iki nokta birbirine hiçbir zaman sabit bir uzaklıktan daha yakın olmaz (@sec:latw-minkowski).

::: example ex:latw-running (Örnek kafes)
$L$, $y \equiv 3x \pmod{11}$ olan $(x, y)$ tam sayı vektörlerinin kümesi olsun. $(1, 3)$ ve $(3, -2)$ vektörleri $L$'dedir, $(23, 14)$ ve $(37, 23)$ de öyledir. İkililerin her biri $L$'nin bir tabanıdır. $B$, satırları $(1, 3)$, $(3, -2)$ olan matris, $B'$ ise satırları $(23, 14)$, $(37, 23)$ olan matris olmak üzere $B' = UB$'dir; burada $U$ şudur:
$$ U = \begin{pmatrix} 8 & 5 \\ 13 & 8 \end{pmatrix}, \qquad \det U = 64 - 65 = -1 . $$
İki determinantın da mutlak değeri $11$'dir: $\det B = -2 - 9 = -11$ ve $\det B' = 23 \cdot 23 - 14 \cdot 37 = 529 - 518 = 11$.
:::

$L$ neden daha küçük bir parça değil de kümenin tamamıdır? $B$'nin satırları, $\mathbb{Z}^2$'nin indeksi $\lvert \det B \rvert = 11$ olan bir alt grubunu gerer (A3, @prop:fab-index-det). $\mathbb{Z}^2$'den $\mathbb{Z}/11$ üzerine örten $(x, y) \mapsto y - 3x \bmod 11$ dönüşümünün çekirdeğinin indeksi $11$'dir ve çekirdek, satırların gerdiği alt grubu içerir. İndeksi $11$ olan bir alt grup, indeksi yine $11$ olan bir başkasının içindeyse ona eşittir.

$(1, 3)$, $(3, -2)$ tabanına iyi taban, $(23, 14)$, $(37, 23)$ tabanına kötü taban diyoruz. Bölümün başındaki @fig:latw-bases ikisini de gösterir. İyi vektörler kısa ve neredeyse diktir. Kötü vektörler uzun ve neredeyse paraleldir: aralarındaki açı $0.54°$'dir. Aynı noktaları gererler, ama bölümün gösterdiği gibi, kötü taban kısa vektörleri gizler, iyi taban ise ortaya çıkarır.

::: proposition prop:latw-bases (Bir kafesin iki tabanı)
$B$ ve $B'$ tersinir, gerçek $n \times n$ matrisler olsun. Satırları ancak ve ancak $\det U = \pm 1$ olan bir $U$ tam sayı matrisi için $B' = UB$ ise aynı kafesi gerer. Bu durumda $\lvert \det B' \rvert = \lvert \det B \rvert$ olur ve bu sayı şu hücrenin hacmidir:
$$ \mathcal{P}(B) = \{ t_1 b_1 + \cdots + t_n b_n : 0 \le t_i < 1 \} . $$ {#eq:latw-cell}
:::

::: proof
İki kafesin aynı olduğunu varsayalım. $B'$'nün her satırı $B$'nin kafesindedir, bu yüzden $B$'nin satırlarının tam sayı katsayılı bir bileşimidir ve bir $U$ tam sayı matrisi için $B' = UB$ olur. Aynı biçimde bir $V$ tam sayı matrisi için $B = VB'$ olur. O zaman $B = VUB$'dir ve $B$ tersinir olduğundan $VU = I$'dır. Demek ki iki tam sayı çarpanıyla $\det V \det U = 1$ ve $\det U = \pm 1$ olur.

Tersine, $U$ determinantı $\pm 1$ olan bir tam sayı matrisi olmak üzere $B' = UB$ olsun. A3'teki @prop:fab-unimodular gereğince $U$'nun satırları $\mathbb{Z}^n$'nin bir tabanını oluşturur. Demek ki her $e_i$ standart vektörü $U$'nun satırlarının tam sayı katsayılı bir bileşimidir ve $VU = I$ olan bir $V$ tam sayı matrisi vardır. $B' = UB$'nin satırları $B$'nin kafesinde, $B = VB'$'nün satırları da $B'$'nün kafesindedir. Demek ki iki kafes aynıdır.

Son olarak $\det B' = \det U \det B = \pm \det B$'dir. A1'deki @thm:det-volume gereğince $B$'nin satırları üzerine kurulan paralelyüzün hacmi $\lvert \det B \rvert$'dir.
:::

Hücre uzayı döşer: her $x \in \mathbb{R}^n$, tek bir $v \in L$ ve tek bir $p \in \mathcal{P}(B)$ için $x = v + p$'dir. $x = t_1 b_1 + \cdots + t_n b_n$ ifadesini gerçek $t_i$'lerle yazın. O zaman $v = \lfloor t_1 \rfloor b_1 + \cdots + \lfloor t_n \rfloor b_n$'dir ve $p$ geri kalandır. Demek ki determinant, her kafes noktasına düşen uzay hacmidir. Düzlemde bu, @fig:latw-bases içindeki her hücrenin alanıdır ve çarpmaya göre tersi olan $1/\det L$, birim alana düşen kafes noktası sayısıdır.

::: pitfall pit:latw-not-basis (Taban olmayan bağımsız vektörler)
Bir vektör uzayında, boyut $n$ ise $n$ bağımsız vektör bir taban oluşturur. Bir kafeste oluşturmayabilirler. $(2, 6)$ ve $(3, -2)$ vektörleri örnek kafestedir ve bağımsızdır, ama $(1, 3)$ bunların tam sayı katsayılı bir bileşimi değildir. Matrislerinin determinantı $-22$, yani mutlak değerce $\det L$'nin iki katıdır, bu yüzden indeksi $2$ olan bir alt kafes gererler. Önerme gereğince, tam ranklı bir $L$ kafesinin $n$ bağımsız vektörü ancak ve ancak determinantları $\pm \det L$ ise bir taban oluşturur.
:::

## Dual kafes

Bir kafes, onu dışarıdan ölçen ikinci bir kafesle birlikte gelir. Regev'in indirgemesi, Kısım 10.8'de, problemlerini dual kafeste bulur.

::: definition def:latw-dual (Bir kafesin duali)
$L$, $\mathbb{R}^n$'de tam ranklı bir kafes olsun. $L$ **Öklid kafesinin duali** (dual of a Euclidean lattice) şu kümedir:
$$ L^* = \{ w \in \mathbb{R}^n : \langle w, v \rangle \in \mathbb{Z} \text{ şu vektörlerin her biri için: } v \in L \} . $$ {#eq:latw-dual}
:::

$B$, $L$'nin bir tabanı ve $D = (B^{-1})^{\mathsf{T}}$ olsun. $D$'nin $d_1, \ldots, d_n$ satırlarının $L^*$'ın bir tabanını oluşturduğunu ileri sürüyoruz. $DB^{\mathsf{T}}$ çarpımı birim matristir, bu yüzden $\langle d_i, b_j \rangle$, $i = j$ için $1$, diğer durumlarda $0$'dır. Bir $w$ vektörü ancak ve ancak her $\langle w, b_j \rangle$ bir tam sayı ise $L^*$'dadır, çünkü $L$'nin öteki noktaları $b_j$'lerin tam sayı katsayılı bileşimleridir. $w = c_1 d_1 + \cdots + c_n d_n$ ifadesini gerçek $c_i$'lerle yazın; $D$ tersinir olduğundan bu olanaklıdır. O zaman $\langle w, b_j \rangle = c_j$ olur. Demek ki ancak ve ancak bütün $c_j$'ler tam sayı ise $w \in L^*$'dır.

Üç sonuç çıkar. Dual, tam ranklı bir kafestir. Determinantı $\lvert \det D \rvert = 1/\det L$'dir. Ayrıca $L^*$'ın duali yine $L$'dir, çünkü $(D^{-1})^{\mathsf{T}}$ matrisi $B$'dir. Büyük bir kafesin duali küçüktür: $L$, $c > 0$ ile ölçeklenirse duali $1/c$ ile ölçeklenir.

::: example ex:latw-dual (Örnek kafesin duali)
İyi taban için $\det B = -11$'dir ve ters matris şudur:
$$ B^{-1} = \frac{1}{11} \begin{pmatrix} 2 & 3 \\ 3 & -1 \end{pmatrix} . $$
Bu matris simetriktir, bu yüzden $D = B^{-1}$'dir ve $L^*$'ın bir tabanı $\frac{1}{11}(2, 3)$, $\frac{1}{11}(3, -1)$'dir. Kontrol edin: $\langle (1, 3), (2, 3) \rangle = 11$ ve $\langle (3, -2), (2, 3) \rangle = 0$. Başka bir deyişle $L^* = \frac{1}{11} \{ (u, v) \in \mathbb{Z}^2 : u + 3v \equiv 0 \pmod{11} \}$'dir ve determinantı $11/121 = 1/11$'dir. En kısa vektörleri, uzunluğu $\sqrt{10}/11 = 0.2875$ olan $\pm \frac{1}{11}(3, -1)$ vektörleridir.
:::

Düzlemde dualin gözle görülebilen bir biçimi vardır. $(3, -1)$ vektörü $(1, 3)$'ün dik açıyla döndürülmüşü, $(2, 3)$ ise $(3, -2)$'nin dik açıyla döndürülmüşüdür. Bu bir rastlantı değildir. $\mathbb{R}^2$'deki bir kafes için her noktayı dik açıyla döndürüp $\det L$'ye bölün; $L^*$'ı elde edersiniz (@exr:latw-dual). @fig:latw-dual iki kafesi birlikte gösterir.

::: figure fig:latw-dual {fig=c9-latw-dual width=0.8}
$L$ örnek kafesi (siyah noktalar) ve $11 L^*$ (vurgu rengindeki halkalar), yani ikisi aynı resme sığsın diye $11$ ile ölçeklenmiş dual. $11L^*$'ın her noktası, $L$'nin bir noktasının başlangıç noktası çevresinde dik açıyla döndürülmüşüdür. $w = \frac{1}{11}(3, -1)$ dual vektörü için $\langle w, x \rangle = j$ gri doğruları ($j = 0, 1, 2$ işaretlidir, ok $11w$'dir) $L$'nin bütün noktalarından geçer.
:::

Resimdeki doğrular bir dual vektörün ne yaptığını gösterir. $w \in L^*$ için, $v \in L$ olmak üzere $\langle w, v \rangle$ değerleri tam sayıdır. Demek ki $L$, aralarındaki uzaklık $1/\lvert w \rvert$ olan paralel $\langle w, x \rangle = j$, $j \in \mathbb{Z}$ doğruları üzerindedir. Kısa bir dual vektör, $L$'yi birbirinden uzak katmanlara ayırır. @sec:latw-minkowski kısmındaki aktarım sınırlarının ve Kısım 10.8'deki ayırt edicilerin arkasındaki resim budur.

::: check chk:latw-opening
1. $(5, 4)$ örnek kafesin bir noktası mıdır? Onu iyi tabanda yazın.
2. $(4, 1)$ ve $(1, 3)$ vektörleri $L$'dedir. $L$'nin bir tabanını oluştururlar mı?
3. $\mathbb{Z}^n$'nin duali nedir? $2\mathbb{Z}^n$'nin duali nedir?
:::

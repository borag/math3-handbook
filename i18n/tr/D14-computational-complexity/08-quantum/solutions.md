---
title: Çözümler
source: content/D14-computational-complexity/08-quantum/solutions.md
source_hash: "53766781"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:bqpc-opening
1. $0$ varışınınki $\frac12 - \frac12 = 0$, $1$ varışınınki $\frac12 + \frac12 = 1$'dir. İkinci toplamda $1 \to 1 \to 1$ yolunun iki negatif işareti vardır.
2. $8$ yol vardır. İki adımdan sonra genlik $0$'da $1$'dir. Demek ki üçüncü adım iki varış için de $\frac{1}{\sqrt2}$ verir ve olasılıklar $\frac12$'dir.
3. İki varışın da genliği $1$ olur. Karelerin toplamı $2$'dir ve bu bir olasılık dağılımı değildir.
:::

::: answer chk:bqpc-qubits
1. $0$ sonucunun olasılığı $\frac{4 + 1}{10} = \frac12$'dir, $1$ sonucununki de öyle. $1$ sonucundan sonra durum $\frac{1}{\sqrt5} (\lvert 01 \rangle + 2 \lvert 11 \rangle)$'dir.
2. Hayır. Bu, $\lvert 0 \rangle \cdot \frac{1}{\sqrt2} (\lvert 0 \rangle - \lvert 1 \rangle)$'dir.
3. Hiçbir şey. Burada $s = 0$'dır ve $s = s^2 t$ denklemi her $t$ için geçerlidir. Taban durumları için, herhangi $\lvert g \rangle$ ve $\lvert h \rangle$ ile, bir kopya mümkündür.
:::

::: answer chk:bqpc-circuits
1. Hadamard kapıları $\frac12 (\lvert 00 \rangle + \lvert 01 \rangle + \lvert 10 \rangle + \lvert 11 \rangle)$ verir. Kontrollü NOT, $10$ ile $11$'in yerlerini değiştirir ve bunların genlikleri eşittir, dolayısıyla durum değişmez. Bu durum $\frac{1}{\sqrt2} (\lvert 0 \rangle + \lvert 1 \rangle)$'in kendisiyle çarpımıdır, dolayısıyla dolanık değildir.
2. $a \vee b = a \oplus b \oplus ab$ olur. Demek ki ilk kübitleri $(a, e)$, $(b, e)$ ve $(a, b)$ olan üç kapı alır.
3. $y = 0$ ile $\frac{1}{\sqrt2} (\lvert 00 \rangle \lvert 0 \rangle \lvert 0 \rangle + \lvert 11 \rangle \lvert 1 \rangle \lvert 1 \rangle) \lvert 11 \rangle$ elde ederiz; burada üçüncü çarpan çalışma kübitidir. Son kısımla birlikte çalışma kübiti iki terimde de $\lvert 0 \rangle$'dır ve onu ayrı bir çarpan olarak yazabiliriz.
:::

::: answer chk:bqpc-class
1. $\lvert 0^w \rangle \lvert 11 \rangle$ durumundan en az $\frac23$ olasılıkla $1$ vermelidir. Örneğin $Q_0$'ın hiç kapısı yoktur ve çıktı kübiti, $1$ olarak başlayan iki kübitten biridir.
2. Durumlar en çok $1000 \cdot 10^{-6} = 10^{-3}$ kadar farklıdır. Demek ki olasılık en çok $2 \cdot 10^{-3}$ değişir.
3. $n \geq 1$ için $w = 0$ olsun ve çıktı kübiti $x$'in birinci kübiti olsun. $n = 0$ için boş kelime kümede değildir. $w = 1$ alın ve çalışma kübiti çıktı kübiti olsun.
:::

::: answer chk:bqpc-simulation
1. Üçüncü harfi $1$ olan varışlar, her birine bir yol gitmek üzere, $011$ ve $111$'dir. Demek ki $E = 2$, $O = 0$ olur ve olasılık $\frac28 = \frac14$'tür.
2. Önce $h = 0$, $E = 1$ ve $O = 0$'dır. Sonra $h = 1$'dir. İki yolun varışları farklıdır, çünkü yeni kübitte farklıdırlar; dolayısıyla $E = 2$ ve $O = 0$ olur. Olasılık iki durumda da $\frac22 = 1$'dir.
3. Yalnızca sonda: birinci sayı $\frac12$'nin üstündedir, ikincisi değildir.
:::

::: answer chk:bqpc-simon
1. $y_1 + y_2 + y_3$ toplamı çift sayı olan kelimeler: $000$, $011$, $101$ ve $110$.
2. Fonksiyon değişmez, dolayısıyla algoritma cevabı zaten bilir. Cevabı bir tabloda tutabilir ve onun yerine yeni bir kelime sorabilir.
3. Devreler her $1^n$'ye en çok $\frac13$ hatayla karar vermelidir. Vaadi sağlamayan bir fonksiyon için cevabın olasılığı $\frac13$ ile $\frac23$ arasında olabilirdi. O zaman bu devreler $L \in \mathrm{BQP}^A$ olduğunu göstermezdi.
:::

::: answer chk:bqpc-search
1. Soru $0, 0, 0, 1$'i, ortalaması $-\frac14$ olan $0, 0, 0, -1$'e değiştirir. Yansıma $-\frac12, -\frac12, -\frac12, \frac12$ verir. Demek ki olasılık $\frac14$'tür.
2. Toplamdan tek bir $x$'e geçiş adımında. $w_i(x)$ ağırlıkları işaretlenmiş yer olmayan çalışmaya aittir, dolayısıyla biz $x$'i seçmeden önce sabittirler. Terimi en çok ortalama kadar olan bir $x$ alırız.
3. $T \geq \frac{1}{12} \cdot 2^{20} = 87\,381.3\ldots$, dolayısıyla en az $87\,382$ soru.
:::

::: answer chk:bqpc-beyond
1. $x = 0$ olan terimler $1$ ve $-1$'dir. $x = 1$ olan terimler $1$ ve $(-1) \cdot (-1) = 1$'dir. Demek ki $\Phi(f, g) = 2 / 2^{3/2} = \frac{1}{\sqrt2}$ olur ve olasılık $\frac12 (1 + \frac{1}{\sqrt2}) = 0.853\ldots$'tür.
2. İki farklı $x$ ve $x'$ kelimesini tahmin eder, $f(x)$ ve $f(x')$'yü sorar ve bunlar eşitse kabul eder.
3. $\mathrm{P}^A = \mathrm{PSPACE}$'tir ve $\mathrm{PSPACE}$ içindeki her kümenin $\mathrm{TQBF}$'ye bir $h$ indirgemesi vardır. Bir Toffoli kapıları devresi $h(x)$'in harflerini ve uzunluğunu hesaplar. Uzunluk $x$'e bağlıdır, ama bir kapının sabit sayıda kübiti vardır. Bu yüzden devre, olası her $k$ uzunluğu için ilk $k$ harfi sorar ve doğru $k$ için olan cevabı alır.
:::

::: answer chk:bqpc-link-unitary
1. Burada $A = 0$ ve $B = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$'dir. Demek ki
$$ \widetilde Y = \begin{pmatrix} 0 & 0 & 0 & 1 \\ 0 & 0 & -1 & 0 \\ 0 & -1 & 0 & 0 \\ 1 & 0 & 0 & 0 \end{pmatrix} . $$
2. $\mathrm{i} (\lvert a \rangle + \mathrm{i} \lvert b \rangle) = - \lvert b \rangle + \mathrm{i} \lvert a \rangle$ eşitliğinden $\lvert \widetilde \varphi \rangle = - \lvert 0 \rangle \lvert b \rangle + \lvert 1 \rangle \lvert a \rangle$ elde ederiz. $x$'in olasılığı önceki gibi $b_x^2 + a_x^2$'dir, dolayısıyla bir ölçüm çarpanı göstermez.
:::

## Alıştırmalar

::: solution exr:bqpc-hadamard
$\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}^2$ çarpımı $2 I$'dır, dolayısıyla $H H = I$ olur. $X$ kapısı $H$'nin satırlarının yerlerini değiştirir: $X H = \frac{1}{\sqrt2} \begin{pmatrix} 1 & -1 \\ 1 & 1 \end{pmatrix}$. O zaman
$$ H X H = \tfrac12 \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix} \begin{pmatrix} 1 & -1 \\ 1 & 1 \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix} = Z . $$
Bu eşitliği iki yandan $H$ ile çarparsak $X = H Z H$ elde ederiz.
:::

::: solution exr:bqpc-measure
(a) $0$ sonucunun olasılığı $\frac{1 + 4}{6} = \frac56$'dır ve geriye $\frac{1}{\sqrt5} (\lvert 00 \rangle + 2 \lvert 01 \rangle)$ durumunu bırakır. $1$ sonucunun olasılığı $\frac16$'dır ve geriye $- \lvert 10 \rangle$ durumunu bırakır.

(b) $0$ sonucunun olasılığı $\frac{1 + 1}{6} = \frac13$'tür ve geriye $\frac{1}{\sqrt2} (\lvert 00 \rangle - \lvert 10 \rangle)$ durumunu bırakır. $1$ sonucunun olasılığı $\frac46 = \frac23$'tür ve geriye $\lvert 01 \rangle$ durumunu bırakır.
:::

::: solution exr:bqpc-product
(a) $\frac{1}{\sqrt2} (\lvert 0 \rangle + \lvert 1 \rangle) \cdot \frac{1}{\sqrt2} (\lvert 0 \rangle - \lvert 1 \rangle)$.

(b) $a_{xy} = b_x c_y$ ise iki taraf da $b_0 b_1 c_0 c_1$'dir. Şimdi $a_{00} a_{11} = a_{01} a_{10}$ olsun. Satırları $(a_{00}, a_{01})$ ve $(a_{10}, a_{11})$ olan matrisin determinantı $0$'dır ve matrisin kendisi $0$ değildir. Demek ki iki satır da, uzunluğu $1$ olan bir $(c_0, c_1)$ vektörünün $b_0$ ve $b_1$ çarpanlarıyla katlarıdır. O zaman $a_{xy} = b_x c_y$ ve $1 = \sum a_{xy}^2 = b_0^2 + b_1^2$ olur. Demek ki $(b_0, b_1)$ de bir durumdur.
:::

::: solution exr:bqpc-cnot
İkinci kübite $H$, sonra kontrollü işareti, sonra yine ikinci kübite $H$ uygulayın. Birinci harf $0$ ise ikinci kübite $H H = I$ uygulanır. $1$ ise ikinci kübite $H Z H = X$ uygulanır (@exr:bqpc-hadamard). Bu, kontrollü NOT'tur.
:::

::: solution exr:bqpc-and
$w_1, \dots, w_{n-2}$ çalışma kübitleri olsun ve $c$'yi tersine çeviren bir Toffoli kapısı için $(a, b \to c)$ yazın.

(a) $(x_1, x_2 \to w_1)$ kapısını, sonra $i = 2, \dots, n - 2$ için $(x_{i+1}, w_{i-1} \to w_i)$ kapılarını uygulayın. Şimdi $w_i = x_1 \cdots x_{i+1}$'dir. $(x_n, w_{n-2} \to y)$ kapısını, sonra ilk $n - 2$ kapıyı ters sırada uygulayın. Bunlar $2 (n-2) + 1 = 2n - 3$ kapıdır.

(b) $D$, $2 (n - 2) - 1$ kapılık şu devre olsun: $i = n - 2, \dots, 2$ için $(x_{i+1}, w_{i-1} \to w_i)$, sonra $(x_1, x_2 \to w_1)$, sonra $i = 2, \dots, n - 2$ için $(x_{i+1}, w_{i-1} \to w_i)$. $D$'nin her $i$ için $w_i$'ye $x_1 \cdots x_{i+1}$ eklediğini iddia ediyoruz. $i = 1$ için bu ortadaki kapıdır. $i \geq 2$ için $w_i$ kübitine, $w_{i-1}$'in eski değerinin $x_{i+1}$ katı ve yeni değerinin $x_{i+1}$ katı eklenir. $2$ modülüne göre toplamları, tümevarımla, $x_1 \cdots x_i$'nin $x_{i+1}$ katıdır.

Devre $(x_n, w_{n-2} \to y)$ kapısını, $D$'yi, aynı kapıyı yeniden ve $D$'yi yeniden uygular. $y$ kübitine, $w_{n-2}$'nin eski ve yeni değerlerinin toplamının $x_n$ katı eklenir ve bu $x_1 \cdots x_n$'dir. İkinci $D$ aynı kelimeleri yeniden ekler ve çalışma kübitlerini eski hâline getirir. Kapıların sayısı $2 + 2 (2n - 5) = 4 (n - 2)$'dir. Go paketimizin `TestBorrowed` testi bu devreleri $3 \leq n \leq 6$ için bütün kelimeler üzerinde çalıştırır.

(c) $g$ çalışma kübiti ve $m = \lceil \frac n2 \rceil$ olsun. $C_1$, $g$'ye $x_1 \cdots x_m$'yi eklesin ve $C_2$, $y$'ye $x_{m+1} \cdots x_n \, g$'yi eklesin. Devre $C_2, C_1, C_2, C_1$'dir. $y$ kübitine, $g$'nin eski ve yeni değerlerinin toplamının $x_{m+1} \cdots x_n$ katı eklenir ve bu $x_1 \cdots x_n$'dir. İkinci $C_1$, $g$'yi eski hâline getirir.

$C_1$ ve $C_2$'yi (b)'deki gibi kurarız. $C_1$'in $m \geq 3$ çarpanı vardır ve $m - 2$ çalışma kübiti gerektirir. $n - m + 1$ tane $x_{m+1}, \dots, x_n, y$ kübiti boştadır ve yeterlidir. $C_2$'nin $n - m + 1 \geq 3$ çarpanı vardır ve $n - m - 1$ çalışma kübiti gerektirir. $m$ tane $x_1, \dots, x_m$ kübiti yeterlidir. Kapıların sayısı $2 \cdot 4 (m - 2) + 2 \cdot 4 (n - m - 1) = 8 (n - 3)$'tür.
:::

::: solution exr:bqpc-closure
(a) $Q_n$, $A$'nın devresi olsun. İki çalışma kübiti daha alın. Önce, başlangıçta $1$ olan iki kübiti kullanarak, iki Toffoli kapısıyla onları $1$ yapın. $Q_n$'nin hiçbir kapısı onlara dokunmaz. Sonra $Q_n$'yi çalıştırın. Bu iki kübitle son bir Toffoli kapısı çıktı kübitini tersine çevirir. Demek ki $1$ sonucunun olasılığı $p$'den $1 - p$'ye değişir.

(b) @prop:bqpc-amplify gereğince $A$ ve $B$ için hatası en çok $2^{-3}$ olan devreler alın. Onun ispatındaki gibi ikisini ayrı kübitler üzerinde, her birini $x$'in kendi kopyasıyla çalıştırın. Bir Toffoli kapısı iki çıktının çarpımını yeni bir kübite yazar ve çıktı budur. Cevap yanlışsa iki çıktıdan en az biri yanlıştır. Bunun olasılığı en çok $\frac18 + \frac18 < \frac13$'tür.
:::

::: solution exr:bqpc-subroutine
Sorusuz bir devre $\mathrm{BQP} \subseteq \mathrm{BQP}^B$ olduğunu gösterir. Öbür kapsama için $A \in \mathrm{BQP}^B$ olsun. @prop:bqpc-amplify ispatı sorularla da işler, dolayısıyla $Q_n$, $A$ için hatası en çok $\frac18$ olan devreler olsun. $T \geq 1$, $Q_n$'deki soruların sayısı için, $n$'nin bir polinomu olan bir sınır olsun.

*Yerine koyma.* $R_k$, $B$ ve uzunluğu $k$ olan kelimeler için hatası en çok $\varepsilon = 4^{-q}$ olan devre olsun; burada $q$ aşağıda seçilir. @prop:bqpc-amplify ispatı gereğince bir makine onu $1^k$ ve $1^q$'dan polinom zamanda yazar: $36 q$ kopya alır. $|u| = k$ olmak üzere $B$'ye bir $\lvert u \rangle \lvert b \rangle$ sorusunun yerine şunu koyun. $u$'yu $k$ sıfırın üzerine kopyalayın. $R_k$'yi kopya ve yeni $\lvert 0^w \rangle \lvert 11 \rangle$ kübitleri üzerinde çalıştırın. Çıktı kübitini bir kontrollü NOT'la $b$'ye ekleyin. $R_k^{-1}$'i çalıştırın ve kopyayı kaldırın. Bunların hepsi, polinom büyüklükte bir $V$ devresidir.

*Bir soru için hata.* Fazladan kübitler başlangıç durumlarında olsun. Bir $u$ kelimesi için $R_k$'nin çalışması bir $\lvert r_u \rangle + \lvert s_u \rangle$ durumu verir; burada $\lvert r_u \rangle$ doğru çıktı harfli kelimeleri, $\lvert s_u \rangle$ ise öbürlerini içerir. $\lvert s_u \rangle$'nun uzunluğunun karesi en çok $\varepsilon$'dur. Çıktı harfi her zaman doğru olsaydı, $R_k^{-1}$ ve kopyanın kaldırılması tam olarak bir sorudan sonraki durumu verirdi. Bu yüzden $U$, $R_k$ ile $R_k^{-1}$ arasında $b$'ye $B(u)$'yu ekleyen dönüşüm olsun. $z$ öbür kübitlerin kelimesi olmak üzere, bir $\sum c_{u,b,z} \lvert u \rangle \lvert b \rangle \lvert z \rangle$ durumu için iki yolun arasındaki fark şu vektörlerin toplamıdır:
$$ \lvert u \rangle \, \lvert z \rangle \, \lvert s_u \rangle \sum_b c_{u,b,z} \bigl( \lvert b \oplus B(u) \oplus 1 \rangle - \lvert b \oplus B(u) \rangle \bigr) . $$
Farklı $(u, z)$ ikilileri için bu vektörler ortogonaldir. Burada $u$'nun hâlâ yerinde olması gerekir ve kopyanın nedeni budur. Son toplamın uzunluğu en çok $2 \sqrt{c_{u,0,z}^2 + c_{u,1,z}^2}$'dir. Demek ki bütün farkın uzunluğu en çok $2 \sqrt \varepsilon = 2^{1-q}$'dur.

*Bütün sorular.* @lem:bqpc-errors ispatındaki gibi soruların yerine birbiri ardına devreleri koyarız. Her yerine koymadan önce durum gerçek sorulardan gelir, dolayısıyla fazladan kübitler başlangıç durumlarındadır. İki son durumun farkının uzunluğu en çok $T \, 2^{1 - q}$'dur ve kabul olasılığı en çok $T \, 2^{2 - q}$ değişir. $2^q \geq 32 T$ ile bu en çok $\frac18$'dir. Hata şimdi en çok $\frac14$'tür, dolayısıyla $A \in \mathrm{BQP}$ olur.
:::

::: solution exr:bqpc-deutsch-jozsa
(a) $\lvert 0^n \rangle$ ile başlayın, her kübite $H$ uygulayın, sorun, her kübite $H$ uygulayın ve ölçün. @eq:bqpc-hadamard-all gereğince $0^n$ kelimesinin genliği $2^{-n} \sum_x (-1)^{f(x)}$'tir. Bu, $f$ sabitse $\pm 1$, öbür durumda $0$'dır. Demek ki ancak ve ancak sonuç $0^n$ ise “sabit” cevabını verin.

(b) $2^{n-1} + 1$ farklı sorudan sonra, iki farklı cevap ikinci durumu, eşit cevaplar ise birinci durumu gösterir. $2^{n-1}$ eşit cevaptan sonra iki durum da mümkündür. Demek ki deterministik bir algoritma sabit bir fonksiyon için daha önce duramaz.

(c) Bağımsız üç rastgele kelime sorun ve ancak ve ancak üç cevap eşitse “sabit” cevabını verin. Sabit bir $f$ için bu doğrudur. Öbür durumda her cevap hilesiz bir paradır ve üçü $2 \cdot \frac18 = \frac14$ olasılıkla eşittir.
:::

::: solution exr:bqpc-bernstein-vazirani
(a) @exr:bqpc-deutsch-jozsa içindeki devreyi kullanın. $y$'nin genliği $2^{-n} \sum_x (-1)^{s \cdot x + x \cdot y} = 2^{-n} \sum_x (-1)^{x \cdot (s \oplus y)}$'dir. Bu, $y = s$ için $1$'dir, dolayısıyla sonuç $s$'dir.

(b) Rastgele seçimleri sabitleyin. Algoritma artık deterministiktir ve en çok $2^q$ cevap dizisinden birini alır. Demek ki en çok $2^q$ farklı sonuç verir ve $2^n$ tane $s$ kelimesinin en çok $2^q$ tanesi için doğrudur. Düzgün dağılımlı bir $s$ için en çok $2^{q-n}$ olasılıkla doğrudur. Bu, rastgele seçimler için de geçerlidir. Demek ki bu olasılığın en çok $2^{q-n}$ olduğu bir $s$ vardır.
:::

::: solution exr:bqpc-no-message
$u$ Alice, $v$ Bob için olmak üzere $a_{uv}$ genlikler olsun. Bob'un $v$ sonucunun olasılığı $\sum_u a_{uv}^2$'dir. Bu, $(a_{uv})_u$ vektörünün uzunluğunun karesidir.

(a) Alice'in $U$ matrisi, her $v$ için bu vektörün yerine $U (a_{uv})_u$ koyar. Uzunluk aynı kalır.

(b) Alice $u$'yu $p(u)$ olasılıkla elde eder. Ondan sonra Bob $v$'yi $a_{uv}^2 / p(u)$ olasılıkla elde eder. Çarpımların $p(u) > 0$ olan bütün $u$'lar üzerindeki toplamı $\sum_u a_{uv}^2$'dir, çünkü $p(u) = 0$ ise $a_{uv} = 0$'dır.
:::

::: solution exr:bqpc-grover
(a) $\lvert w \rangle$ işaretlenmiş yerin taban vektörü olsun ve $\lvert r \rangle$, öbür $N - 1$ yerdeki genlikleri eşit ve pozitif olan durum olsun. O zaman $\lvert u \rangle = \cos \theta \lvert r \rangle + \sin \theta \lvert w \rangle$ olur. $t$ adımdan sonra durumun, $\alpha = (2t+1) \theta$ ile $\cos \alpha \lvert r \rangle + \sin \alpha \lvert w \rangle$ olduğunu gösteriyoruz. $t = 0$ için bu doğrudur. Soru, işaretlenmiş genliğin işaretini değiştirir, yani $\alpha$'nın yerine $- \alpha$ koyar. İkinci kapı $\lvert u \rangle$'yu korur ve ona ortogonal vektörlerin işaretini değiştirir. Düzlemimizde bu, açısı $\theta$ olan doğruya göre yansımadır ve $- \alpha$'nın yerine $2 \theta + \alpha$ koyar. Demek ki açı $2 \theta$ kadar büyür. İşaretlenmiş yerin olasılığı $\sin^2 \alpha$'dır.

(b) $\frac{\pi}{4 \theta} - 1 < t \leq \frac{\pi}{4 \theta}$ olduğundan, $(2t+1) \theta$ açısı $\frac{\pi}{2} - \theta$ ile $\frac{\pi}{2} + \theta$ arasındadır. Demek ki olasılık en az $\cos^2 \theta = 1 - \frac1N$'dir. $\theta \geq \sin \theta = \frac{1}{\sqrt N}$ olmasından $t \leq \frac{\pi}{4} \sqrt N$ elde ederiz.
:::

::: solution exr:bqpc-unknown
(a) $\lvert w \rangle$ şimdi işaretlenmiş $M$ yerdeki genlikleri eşit olan durum olsun. @exr:bqpc-grover çözümü aynen geçerlidir ve $t$ adımdan sonra işaretlenmiş bir yerin olasılığı $\sin^2 ((2t+1) \theta) = \frac12 - \frac12 \cos ((2t+1) \, 2 \theta)$'dır. $2 \sin \beta \cos ((2t+1) \beta) = \sin ((2t+2) \beta) - \sin (2t \beta)$ eşitliğinden $\sum_{t=0}^{m-1} \cos ((2t+1) \beta) = \frac{\sin (2 m \beta)}{2 \sin \beta}$ elde ederiz. $\beta = 2 \theta$ ile $t$ üzerindeki ortalama, iddia edilen sayıdır.

(b) $m \geq \frac{1}{\sin 2 \theta}$ ise (a)'daki olasılık en az $\frac12 - \frac14 = \frac14$'tür. $M \leq \frac34 N$ için $\sin 2 \theta = 2 \sqrt{M/N} \sqrt{1 - M/N} \geq \sqrt{M/N} \geq \frac{1}{\sqrt N}$ olur. Demek ki $m = \lceil \sqrt N \rceil$ yeterlidir. Algoritma önce rastgele bir yer sorar. Bu yer işaretlenmiş değilse, bu $m$ ile (a)'yı yapar ve ölçtüğü yeri sorar. $M > \frac34 N$ ise birinci soru $\frac34$'ün üstünde bir olasılıkla işaretlenmiş bir yer bulur. Soruların sayısı en çok $1 + (m - 1) + 1 \leq \sqrt N + 2$'dir.
:::

::: solution exr:bqpc-garbage
(a) $x \neq x'$ için $f(x) = f(x')$ olsun. $\lvert x \rangle - \lvert x' \rangle$ vektörünün uzunluğu $\sqrt2$'dir ve dönüşüm onu $0$'a gönderir. Ortogonal bir matris ise uzunlukları korur.

(b) Sonda kelimeler $\lvert y \rangle \lvert f(x) \rangle \lvert x \rangle$'tir. Her $y$ ve her $x$ için, genliği $\pm 2^{-n}$ olan bir yol vardır. Hiçbir şey birbirini götürmez, çünkü farklı $x$'ler farklı varışlar verir. Demek ki her $s$ için her $y$'nin olasılığı $2^n \cdot 4^{-n} = 2^{-n}$'dir. Sonuçlar $s$ hakkında hiçbir şey söylemez.
:::

::: solution exr:bqpc-parity
(a) Başlangıçta genlikler $X$'e bağlı değildir. Bir kapı onların yerine sabit katsayılı doğrusal birleşimlerini koyar, dolayısıyla derece büyümez. Bir sorudan sonra, parçaları $i$ ve $b$ olan bir kelimenin genliği şudur:
$$ (1 - X_i) \, a_{i, b} + X_i \, a_{i, b \oplus 1} , $$
burada $a$'lar sorudan önceki genliklerdir. Demek ki derece en çok $1$ büyür. Sonda en çok $T$'dir. Kabul olasılığı genliklerin karelerinin bir toplamıdır ve derecesi en çok $2T$'dir.

(b) Bir tek terimli almak yeterlidir. $N$'den az değişkeni vardır, dolayısıyla en az bir $X_i$ onda geçmez. $X$ kelimeleri, yalnızca $i$ numaralı harfte farklı olan çiftler oluşturur. Her çiftte tek terimlinin değerleri eşit, işaret ise farklıdır. Demek ki toplam $0$'dır.

(c) $P(X)$, “tek” cevabının olasılığı olsun. Bu, paritesi tek olan $2^{N-1}$ tane $X$ kelimesi için en az $\frac23$, paritesi çift olanlar için en çok $\frac13$'tür. Demek ki (b)'deki toplam en çok $2^{N-1} (\frac13 - \frac23) < 0$'dır. Demek ki $P$'nin derecesi en az $N$'dir ve $2T \geq N$ olur.

(d) Bir soru $X_i \oplus X_j$'yi verir: bir işaret sorusu $\frac{1}{\sqrt2} (\lvert i \rangle + \lvert j \rangle)$'den $\frac{1}{\sqrt2} ((-1)^{X_i} \lvert i \rangle + (-1)^{X_j} \lvert j \rangle)$ yapar. Ortak bir işaret farkıyla bu, $\frac{1}{\sqrt2} (\lvert i \rangle + \lvert j \rangle)$ ya da $\frac{1}{\sqrt2} (\lvert i \rangle - \lvert j \rangle)$'dir. Bu iki durum ortogonaldir ve bir kapı onları iki taban durumuna gönderir. Bunu $\lfloor \frac N2 \rfloor$ çift için yapın. $N$ tek sayı ise bir soru daha son harfi verir.
:::

::: solution exr:bqpc-threshold
(a) @thm:bqpc-pp ispatındaki gibi $h \geq 1$ olmak üzere $g(x) = 4^h + E - O$ olsun. O ispatın birinci durumu gereğince $g(x)$, bir makinenin polinom zamanda kabul ettiği $(y, y', c)$ kelimelerinin sayısıdır, dolayısıyla $g \in \mathrm{\#P}$ olur. Deterministik makine $Q_n$'yi yazar, $h$'yi hesaplar ve $g(x)$'i sorar. @eq:bqpc-pairs gereğince $1$ sonucunun olasılığı $2^{-h} (g(x) - 4^h)$'dir. Bu, $\frac12$'nin üstündeyse makine kabul eder.

(b) $A$ yeni sınıfta olsun. @thm:bqpc-pp ispatı yalnızca $x \in A$'nın ancak ve ancak olasılık $\frac12$'nin üstündeyse geçerli olmasını kullanır. Demek ki $A \in \mathrm{PP}$ olur. Öbür yön için $M$, $A \in \mathrm{PP}$ için @def:bppr-classes içindeki gibi bir makine olsun. @thm:bqpc-bpp ispatındaki devre $1$ sonucunu $\Pr[M(x) \text{ kabul eder}]$ olasılıkla verir. Bu, ancak ve ancak $x \in A$ ise $\frac12$'nin üstündedir.
:::

::: solution exr:bqpc-space
Katmanların sayısı, $K = \lceil \log d \rceil$ olmak üzere, $2^K$ olana kadar boş katmanlar ekleyin. $2^k$'nin bir katında başlayan, $2^k$ katmanlık bir parça için $G$, elemanları $G_{zx}$ olan matrisi olsun. Noktadan sonra $b$ ikili basamağı olan yaklaşık $G'_{zx}$ elemanlarını hesaplarız.

*Özyineleme.* $k = 0$ için eleman, bir katmanın kapılarının elemanlarının bir çarpımıdır. Bu, $0$ ya da bir $j \leq n$ için $\pm 2^{-j/2}$'dir ve onu en çok $2^{-b}$ hatayla yuvarlarız. $k \geq 1$ için $F$ ilk yarı, $L$ ikinci yarı olmak üzere $G = L F$ olsun. Makine bütün $w \in \{0, 1\}^n$ kelimelerini dolaşır, $L'_{zw}$ ve $F'_{wx}$'i birbiri ardına hesaplar ve en çok $2^{-b}$ hatayla yuvarlanmış çarpımlarını bir toplama ekler.

*Hatalar.* $2^n$ satırlı ve $2^n$ sütunlu, elemanlarının mutlak değeri en çok $\eta$ olan bir matrisin normu en çok $2^n \eta$'dır. $\varrho = 4^n 2^{-b}$ olsun ve $e_k$, $2^k$ katmanlık parçalar için $G' - G$'nin en büyük normu olsun. O zaman $e_0 \leq 2^n 2^{-b} \leq \varrho$ olur. $k \geq 1$ için yuvarlama, elemanları en çok $2^n 2^{-b}$ olan, dolayısıyla normu en çok $\varrho$ olan bir hata matrisi ekler. $L' F' - L F = (L' - L) F' + L (F' - F)$ ve $\lVert F' \rVert \leq 1 + e_{k-1}$ olur. Demek ki $e_{k-1} \leq 1$ olduğu sürece
$$ e_k \leq e_{k-1} (1 + e_{k-1}) + e_{k-1} + \varrho \leq 3 e_{k-1} + \varrho . $$
Tümevarımla $e_k \leq \bigl( \frac32 \cdot 3^k - \frac12 \bigr) \varrho$ olur. $3^K < 3 \cdot 3^{\log d} \leq 3 d^2$ olduğundan, $b = 2n + 2 \lceil \log d \rceil + 9$ seçimi $e_K \leq \frac{9}{2} \, d^2 \, 4^n \, 2^{-b} < \frac{1}{100}$ verir.

*Karar.* $x$ başlangıç kelimesi için yaklaşık son vektör, gerçek vektörden en çok $\frac{1}{100}$ kadar farklıdır. Makine, çıktı harfi $1$ olan bütün $z$'ler için onun elemanlarının karelerini toplar. @lem:bqpc-errors ispatındaki gibi hata en çok $\frac{1}{100} (2 + \frac{1}{100})$'dür. $2^n$ karenin $b$ basamağa yuvarlanması en çok $2^{n-b} < \frac{1}{100}$ ekler. Demek ki makine toplamı $\frac12$ ile karşılaştırabilir.

*Alan.* Özyinelemenin her düzeyi $z$, $x$, $w$, parçanın numarası, bir toplam ve bir çarpanı $O(n + b + \log d) = O(n + \log d)$ hücrede tutar. $K + 1$ düzey vardır. Bir katman, $O(\log (nd))$ hücrelik sayaçlarla girdiden okunur. $\log d \leq n$ ile alan $O(n \log d)$'dir.

*Zaman.* $k$ düzeyindeki bir hesaplama, $k - 1$ düzeyinde $2^{n+1}$ hesaplama çağırır. Demek ki $0$ düzeyinde en çok $2^{(n+1) K}$ çağrı vardır ve $K \leq 2 \log d$ olduğundan bu en çok $d^{2 (n+1)}$'dir. Her biri, $n$ ve $d$'ye göre polinom zaman alır. Son toplam için $2^n \leq d^n$ elemana ihtiyacımız vardır. $d \geq 2$ olduğundan hepsi birlikte $d^{O(n)}$'dir.
:::

::: solution exr:bqpc-random-circuit
(a) Uzunluk, yuvarlama farkıyla $1$'dir. En büyük $p_x$ $0.012032$'dir; bu, $\frac{1}{1024}$ ortalamasının yaklaşık on iki katıdır. $\sum_x p_x^2 = 0.003043$'tür. `TestRandomCircuit` testi bu sayıları doğrular.

(b) $g_i = |g| \, a_i$ eşitliğinden ve bağımsızlıktan $\mathbb{E}[g_i^4] = \mathbb{E}[|g|^4] \, \mathbb{E}[a_i^4]$ elde ederiz. Sol taraf $3$'tür. Ayrıca $\mathbb{E}[|g|^4] = \sum_{i, j} \mathbb{E}[g_i^2 g_j^2] = 3 N + N (N-1) = N (N + 2)$ olur. Demek ki $\sum a_i^4$'ün ortalaması $\frac{3}{N+2}$'dir. $N = 1024$ için bu $0.002924$'tür. Rastgele devre buna yakın bir sayı verir; düzgün bir dağılım ise $\frac{1}{1024} = 0.000977$ verirdi.
:::

::: solution exr:bqpc-lean
`dot` adımı @eq:bqpc-product-dot eşitliğidir ve `keep` üniter bir matrisin iç çarpımı koruduğunu söyler. O zaman `h`, $s$ `star ψ ⬝ᵥ φ` iç çarpımı olmak üzere, $s = s^2$ denklemidir.

```lean
import Mathlib.Basic.Complex.Basic
import Mathlib.LinearAlgebra.UnitaryGroup

open Matrix

variable {m : Type*} [Fintype m] [DecidableEq m]

/-- The product of two vectors, as a vector on pairs. -/
def tens (u v : m → ℂ) : m × m → ℂ := fun p => u p.1 * v p.2

theorem mul_unitary {U V : Matrix m m ℂ} (hU : U ∈ unitaryGroup m ℂ)
    (hV : V ∈ unitaryGroup m ℂ) : U * V ∈ unitaryGroup m ℂ := by
  rw [mem_unitaryGroup_iff'] at *
  rw [star_mul, mul_assoc, ← mul_assoc (star U), hU, one_mul, hV]

theorem no_cloning {U : Matrix (m × m) (m × m) ℂ} (hU : U ∈ unitaryGroup (m × m) ℂ)
    {e ψ φ : m → ℂ} (he : star e ⬝ᵥ e = 1)
    (hψ : U *ᵥ tens ψ e = tens ψ ψ) (hφ : U *ᵥ tens φ e = tens φ φ) :
    star ψ ⬝ᵥ φ = 0 ∨ star ψ ⬝ᵥ φ = 1 := by
  have dot (a b c d : m → ℂ) :
      star (tens a b) ⬝ᵥ tens c d = (star a ⬝ᵥ c) * (star b ⬝ᵥ d) := by
    simp only [tens, dotProduct, Fintype.sum_prod_type, Finset.sum_mul_sum, Pi.star_apply,
      star_mul']
    exact Finset.sum_congr rfl fun i _ => Finset.sum_congr rfl fun j _ => by ring
  have keep (x y : m × m → ℂ) : star (U *ᵥ x) ⬝ᵥ (U *ᵥ y) = star x ⬝ᵥ y := by
    rw [star_mulVec, dotProduct_mulVec, vecMul_vecMul, ← star_eq_conjTranspose,
      mem_unitaryGroup_iff'.1 hU, vecMul_one]
  have h := keep (tens ψ e) (tens φ e)
  rw [hψ, hφ, dot, dot, he, mul_one] at h
  exact IsIdempotentElem.iff_eq_zero_or_one.1 h
```
:::

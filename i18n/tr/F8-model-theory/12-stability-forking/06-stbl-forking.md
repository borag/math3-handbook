---
title: "Bölünme ve çatallanma"
source: content/F8-model-theory/12-stability-forking/06-stbl-forking.md
source_hash: "aeb2bac4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir mirasçı, bir model üzerindeki bir tipe yeni hiçbir şey eklemez. Şimdi, tek bir formülün sağlamayabileceği ve her $A$ kümesi üzerinde anlamlı olan bir koşul arıyoruz. Düşünce, kopyaları saymaktır. Bir $\varphi(x, b)$ formülü, $b$'nin $A$ üzerinde, kümelerinin hiçbir ortak noktası olmayan sonsuz sayıda kopyası varsa, $A$ üzerinde $x$ hakkında çok şey söyler.

$T$'nin $\mathbb{U}$ büyük modelinde çalışın. Sıralılar ve küçük kümeler $\mathbb{U}$ içindedir.

::: definition def:stbl-dividing (Bölünme)
$\varphi(x, y)$ bir formül, $b$ bir sıralı ve $A$ küçük bir küme olsun. $A$ üzerinde ayırt edilemez olan ve $b_0 = b$ olan bir $(b_i)_{i \in \mathbb{N}}$ dizisi, $\{\varphi(x, b_i) : i \in \mathbb{N}\}$ kümesinin $\mathbb{U}$ içinde çözümü olmayacak biçimde varsa $\varphi(x, b)$ formülü $A$ üzerinde *bölünür*. Bu özelliğe **bölünme** (dividing) denir.
:::

$\mathbb{U}$ modeli doygundur, dolayısıyla $\varphi(x, b_i)$'ler arasında, ortak çözümü olmayan sonlu sayıda formül vardır. Dizi ayırt edilemez olduğundan, hiçbir $k$ tanesinin ortak çözümü olmayan bir $k$ vardır. Hiç çözümü olmayan bir formül her küme üzerinde bölünür: bütün $i$'ler için $b_i = b$ alın.

::: example ex:stbl-dividing-classes (Eşitlik ve sınıflar)
Yapısız sonsuz bir kümede $x = b$, ancak ve ancak $b \notin A$ ise $A$ üzerinde bölünür. $b \notin A$ ise $A$'nın dışında farklı $b_0 = b, b_1, b_2, \dots$ elemanlarını alın. $\mathbb{U}$'nun permütasyonları otomorfizma olduğundan bu dizi $A$ üzerinde ayırt edilemezdir. Hiçbir $x$ bunların ikisine birden eşit değildir. $b \in A$ ise $A$ üzerinde ayırt edilemez olan her dizide bütün $i$'ler için $b_i = b$'dir ve $b$ bir çözümdür.

$E$, hepsi sonsuz olan sonsuz sayıda sınıflı bir denklik bağıntısı olsun. $x \mathrel{E} b$ formülü, ancak ve ancak $b$'nin sınıfı $A$'nın hiçbir elemanını içermiyorsa $A$ üzerinde bölünür. İspat, $A$'nın hiçbir elemanını içermeyen farklı sınıfların $b_i$ elemanlarıyla aynıdır.
:::

::: example ex:stbl-dividing-lines (Karmaşık sayılar üzerindeki düzlemde doğrular)
$M$, $\mathbb{C}$ içindeki cebirsel sayıların cismi olsun ve $b, b'$ cebirsel bağımsız karmaşık sayılar olsun. Parametresi $(b, b')$ olan $x_2 = b x_1 + b'$ doğrusunu ele alın. Bütün bileşenleri birlikte cebirsel bağımsız olan ve $(b, b')$ ile başlayan sonsuz sayıda $(b_i, b'_i)$ ikilisi alın. @prop:mtyp-prime-ideals gereğince böyle bir dizi $M$ üzerinde ayırt edilemezdir. Bu doğruların hiçbir üçünün ortak noktası yoktur. $x$ bunların üçünün üzerinde olsaydı, bu $i$'ler için $(b_i, 1, b'_i)$ satırlarının determinantı $0$ olurdu. Bu, bileşenler arasında bir polinom bağıntısıdır. Demek ki formül $M$ üzerinde bölünür.

$x_2 = b x_1$ doğrusu $M$ üzerinde bölünmez. $(0, 0)$ noktasını içerir, her $x_2 = b_i x_1$ doğrusu da onu içerir. @fig:stbl-dividing iki aileyi de gösterir.
:::

::: figure fig:stbl-dividing {fig=f8-stbl-dividing width=0.9}
Solda birinci ailenin altı doğrusu. Herhangi ikisi kesişir ve hiçbir üçünün ortak noktası yoktur. Sağda ikinci ailenin, koordinatları cebirsel olan ortak bir noktadan geçen altı doğrusu. Resim gerçek doğruları ve sonsuz sayıda doğrunun yalnızca altısını gösterir.
:::

Bölünmenin bir kusuru vardır. Tanım bize, bölünen iki formülün tikel evetlemesinin yine bölünen bir formül olduğunu söylemez.

::: definition def:stbl-forking (Çatallanma)
$\varphi(x, b)$ formülü, $A$ üzerinde bölünen $\psi_1(x, c_1), \dots, \psi_k(x, c_k)$ formülleri aşağıdaki geçerli olacak biçimde varsa $A$ üzerinde *çatallanır*:
$$ \models \forall x \, \big( \varphi(x, b) \to \psi_1(x, c_1) \vee \dots \vee \psi_k(x, c_k) \big) . $$
Bir tip, $A$ üzerinde çatallanan bir formül içeriyorsa $A$ üzerinde *çatallanır*, $A$ üzerinde bölünen bir formül içeriyorsa $A$ üzerinde *bölünür*. Bu özelliğe **çatallanma** (forking) denir.
:::

Bölünen bir formül, $k = 1$ ile, çatallanır da. Kazanç şudur. $q(x)$, $B$ üzerinde, tümel evetlemeler altında kapalı olan ve $A \subseteq B$ üzerinde çatallanmayan bir kısmi tip olsun. O zaman $q$, $B$ üzerinde, $A$ üzerinde çatallanmayan bir tam tipin içindedir. Çünkü aksi hâlde $q$'nun ve $A$ üzerinde çatallanan bütün $\mathcal{L}(B)$-formüllerinin değillemelerinin ortak çözümü olmazdı. Kompaktlık gereğince $q$'nun bir formülü, çatallanan formüllerin bir tikel evetlemesini gerektirirdi, dolayısıyla kendisi çatallanırdı.

## Kararlı bir teoride bir model üzerinde

Kararlı bir teorinin bir modeli üzerinde iki kavramın da somut bir anlamı vardır. Bir formül, ancak ve ancak modelde çözümü yoksa bölünür. İspat, $b$'nin kopyalarından oluşan iyi bir dizi gerektirir.

::: lemma lem:stbl-heir-sequence (Mirasçıların bir dizisi ayırt edilemezdir)
$\mathfrak{M}$ bir model, $b$, $r = \operatorname{tp}(b / M)$ tanımlanabilir olan bir sıralı ve $b_0 = b$ olsun. Her $i \geq 1$ için $b_i$, $r$'nin $M \cup \{b_0, \dots, b_{i-1}\}$ üzerindeki mirasçısını gerçeklesin. O zaman $(b_i)_{i \in \mathbb{N}}$ dizisi $M$ üzerinde ayırt edilemezdir.
:::

::: proof
$n$ üzerinde tümevarımla, bütün $i_0 < \dots < i_n$ için $(b_{i_0}, \dots, b_{i_n})$ ve $(b_0, \dots, b_n)$'nin $M$ üzerindeki tiplerinin aynı olduğunu gösteririz. $n = 0$ için iki tip de $r$'dir. $n \geq 1$ olsun ve $\chi(y_0, \dots, y_n)$ bir $\mathcal{L}(M)$-formülü olsun. $y_n$'yi nesne, öbür değişkenleri parametre olarak okuruz. $b_{i_n}$ sıralısı, $r$'nin, $b_{i_0}, \dots, b_{i_{n-1}}$'i içeren bir küme üzerindeki mirasçısını gerçekler. Demek ki @lem:stbl-definable-heir lemmasının 2. maddesi gereğince
$$ \models \chi(b_{i_0}, \dots, b_{i_n}) \quad \text{ancak ve ancak} \quad \models d_r \chi(b_{i_0}, \dots, b_{i_{n-1}}) . $$
Tümevarım gereğince sağ taraf $\models d_r \chi(b_0, \dots, b_{n-1})$'e denktir. Aynı lemma gereğince bu, $\models \chi(b_0, \dots, b_n)$'ye denktir.
:::

::: theorem thm:stbl-forking-models (Bir model üzerinde çatallanma)
$T$ kararlı, $\mathfrak{M}$ bir model, $\varphi(x, y)$ bir $\mathcal{L}(M)$-formülü ve $b$, $\mathbb{U}$ içinde bir sıralı olsun. Aşağıdakiler denktir.

1. $\varphi(x, b)$'nin $M$ içinde bir çözümü vardır.
2. $\varphi(x, b)$, $M$ üzerinde çatallanmaz.
3. $\varphi(x, b)$, $M$ üzerinde bölünmez.
:::

::: proof
*1'den 2'ye.* $M$ içindeki $m$ bir çözüm olsun ve $\varphi(x, b)$, $\psi_1(x, c_1) \vee \dots \vee \psi_k(x, c_k)$'yi gerektirsin. O zaman en az bir $j$ için $\models \psi_j(m, c_j)$ olur. $(e_i)$, $e_0 = c_j$ olmak üzere $M$ üzerinde ayırt edilemez olsun. Bütün $e_i$'lerin $M$ üzerindeki tipi aynıdır. Demek ki $m$ her $\psi_j(x, e_i)$'yi sağlar ve $\psi_j(x, c_j)$, $M$ üzerinde bölünmez. Demek ki $\varphi(x, b)$, $M$ üzerinde çatallanmaz.

*2'den 3'e.* Bölünen bir formül çatallanır da.

*3'ten 1'e.* $\varphi(x, b)$'nin $M$ içinde çözümü olmadığını ve $M$ üzerinde bölünmediğini varsayalım. $T$ kararlı olduğundan $r = \operatorname{tp}(b / M)$ tipi tanımlanabilirdir. $b_0 = b$ ile @lem:stbl-heir-sequence lemmasının $(b_i)$ dizisini alın. $M$ üzerinde ayırt edilemezdir, dolayısıyla $\varphi(x, b_i)$ formüllerinin ortak bir çözümü vardır. $b_i$ ile $b$'nin $M$ üzerindeki tipi aynı olduğundan hiçbir $\varphi(x, b_i)$'nin $M$ içinde çözümü yoktur. @thm:stbl-unique-heir gereğince de $b_i$'nin $M \cup \{b_0, \dots, b_{i-1}\}$ üzerindeki tipi $r$'nin bir komirasçısıdır.

$N$'yi sabit tutun. $b_N, b_{N-1}, \dots, b_0$'ın yerine birer birer $M$ içindeki $m_0, m_1, \dots, m_N$ sıralılarını koyarız ve bu arada $M$ içinde $a_0, \dots, a_N$ sıralılarını seçeriz. $j < n$ için $m_j$ ve $a_j$'nin seçilmiş olduğunu ve
$$ \varphi(x, m_0), \dots, \varphi(x, m_{n-1}), \varphi(x, b_0), \dots, \varphi(x, b_{N-n}) $$
formüllerinin ortak bir çözümü olduğunu varsayalım. $n = 0$ için bu böyledir. $y$ ile ilgili aşağıdaki ifade $y = b_{N-n}$ için doğrudur.

1. $j < n$ için $\varphi(x, m_j)$, $i < N - n$ için $\varphi(x, b_i)$ ve $\varphi(x, y)$ formüllerinin ortak bir çözümü vardır.
2. Her $i < n$ için $\varphi(a_i, y)$ yanlıştır.

Bu ifadenin parametreleri $M \cup \{b_0, \dots, b_{N-n-1}\}$ içindedir. $b_{N-n}$'nin bu küme üzerindeki tipi bir komirasçıdır, dolayısıyla $M$ içindeki bir $y = m_n$ ifadeyi sağlar. Özel olarak $\varphi(x, m_0), \dots, \varphi(x, m_n)$'nin ortak bir çözümü vardır. Bunlar $M$ üzerindeki formüllerdir, dolayısıyla $M$ içinde bir ortak çözümleri vardır. $a_n$ böyle bir çözüm olsun. Bir sonraki adım başlayabilir.

Sonunda $\varphi(a_i, m_j)$, $j \leq i$ ise $a_i$'nin seçimi gereğince doğru, $i < j$ ise $m_j$'nin seçimi gereğince yanlıştır. Demek ki $\neg \varphi$'nin uzunluğu $N + 1$ olan bir merdiveni vardır. $N$ keyfî olduğundan $\varphi$ kararlı değildir; bu bir çelişkidir. (Kısım 12.2'nin açıkladığı gibi, $\varphi$'nin $M$ içindeki parametrelerinin bir zararı yoktur.)
:::

::: corollary cor:stbl-forking-types (Tek bir genişlemenin dört adı)
$T$ kararlı, $\mathfrak{M}$ bir model, $M \subseteq B$ olsun ve $q \in S_n(B)$, $p \in S_n(M)$'yi genişletsin. Aşağıdakiler denktir: $q$, $p$'nin bir mirasçısıdır; $q$, $p$'nin bir komirasçısıdır; $q$, $M$ üzerinde bölünmez; $q$, $M$ üzerinde çatallanmaz. Her $p$ ve her $B$ için böyle tam olarak bir $q$ vardır.
:::

::: proof
@thm:stbl-unique-heir gereğince $B$ üzerinde tam olarak bir mirasçı vardır ve bu tek komirasçıdır. @thm:stbl-forking-models gereğince $q$'nun bir formülünün $M$ içinde ancak ve ancak formül $M$ üzerinde bölünmüyorsa, ve ancak ve ancak formül $M$ üzerinde çatallanmıyorsa bir çözümü vardır. Demek ki son üç koşul denktir.
:::

Teorem kararlılık gerektirir. Uç noktasız yoğun bir sıralamada $\mathfrak{M} = (\mathbb{Q}, <)$ ve $b$ bütün rasyonel sayılardan büyük olsun. O zaman $x > b$'nin $M$ içinde çözümü yoktur. Ama $M$ üzerinde bölünmez. $\mathbb{U}$ doygun olduğundan, herhangi $b_0, b_1, b_2, \dots$ için bunların hepsinden büyük bir eleman vardır. @exr:stbl-interval hangi aralıkların bölündüğünü ortaya çıkarır.

::: check chk:stbl-forking

1. $\mathbb{Q}$ üzerinde sonsuz bir vektör uzayında $b$, $A$ alt uzayının dışında bir vektör olsun. $x = b$'nin $A$ üzerinde bölündüğünü gösterin.
2. $E$, ikisi de sonsuz olan tam olarak iki sınıflı bir denklik bağıntısı olsun. $x \mathrel{E} b$, $\emptyset$ üzerinde bölünür mü?
3. $\varphi(x, b)$, $A$ üzerinde bölünsün ve $A_0 \subseteq A$ olsun. $\varphi(x, b)$'nin $A_0$ üzerinde bölündüğünü gösterin.
:::

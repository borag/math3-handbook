---
title: Makrolar ve akış şemaları
source: content/F5-computability/01-register-machines/04-rgm-macros.md
source_hash: "2556645f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mult şimdiden dokuz komuta ihtiyaç duyuyor ve bir sayının asal olup olmadığını test eden bir program çok daha fazlasını isterdi. Programcılar bu tür programları komut komut yazmaz. Komut bloklarının yerine geçen satırlar yazarlar ve açıcı denen bir program bu satırları komutlara dönüştürür. Bu kısım, goto, clear, copy ve call olmak üzere dört satırı tanımlar ve açıcının programın anlamını koruduğunu ispatlar. Bundan sonra bu satırları serbestçe kullanabiliriz.

## Dört makro

Numaralı bir satır listesine *makro program* denir. Her satır bir komut ya da aşağıdaki makrolardan biridir. Adı geçen yazmaçlar $r$, $s$ ve $a_1, \dots, a_j$'dir, $k$ ise bir sayıdır.

1. $\mathrm{goto}\ k$: $k$ numaralı satıra gider.
2. $\mathrm{clear}(r)$: $R_r$'yi $0$ yapar ve sonraki satıra geçer.
3. $\mathrm{copy}(r, s)$: $R_s$'yi $R_r$'deki sayıya eşitler, $R_r$'yi korur ve sonraki satıra geçer.
4. $R_s \leftarrow Q(R_{a_1}, \dots, R_{a_j})$, burada $Q$ bir programdır: $Q$'yu kendi yazmaçlarında $R_{a_1}, \dots, R_{a_j}$ girdisiyle çalıştırır. Çalışma durursa $R_s$'yi çalışmanın $\varphi^{(j)}_Q(R_{a_1}, \dots, R_{a_j})$ değerine eşitler ve sonraki satıra geçer. Durmazsa sonsuza kadar çalışır.

Komutlarda olduğu gibi, bir satırın bir satır numarası olmayan bir sayıya atlaması makro programı durdurur. $\mathrm{halt}$ satırı da durdurur. Bir satırın çağırdığı program yalnızca kendi yazmaçlarını görür, bu yüzden makro programın yazmaçlarından yalnızca $R_s$'yi değiştirebilir. Ona alt program diyoruz.

Her makronun açılımı, makro programın adını anmadığı yazmaçları kullanır. $m$, makro programın çağırdığı programların dışında adını andığı en büyük yazmaç olsun. Girdilerinin sayısı daha büyükse $m$ o sayı olsun. Bir girdi yazmacı, hiçbir satır onun adını anmasa da girdisini tutar, bu yüzden yeni bir yazmaç olarak kullanılamaz. Açılım $z = m + 1$ yazmacını alır. Hiçbir komut onu artırmaz, böylece $\mathrm{dec}(z, k)$ “$k$'ye git” anlamına gelir. Kopyalama için bir geçici yazmaç olarak $t = m + 2$'yi alır. Her çağrı satırı, bunlardan sonra gelen, kendine ait yeni $u_0, u_1, \dots, u_q$ yazmaç bloğunu alır: alt programın her yazmacı ve girdisi için bir tane.

- $\mathrm{goto}\ k$, $\mathrm{dec}(z, k)$ olur.
- $\mathrm{clear}(r)$ iki komut olur: $R_r = 0$ olduğunda $\mathrm{dec}(r, \cdot)$ bloktan dışarı atlar, $\mathrm{dec}(z, \cdot)$ ise bloğa geri döner.
- $\mathrm{copy}(r, s)$ dokuz komut olur ve @fig:rgm-macro içindeki resimde çizilmiştir: $R_s$ temizlenir, $R_r$ hem $R_s$'ye hem $R_t$'ye taşınır, $R_t$ yeniden $R_r$'ye taşınır. $R_r$ sayısı $R_t$ sayesinde korunur ve $R_t$ sonunda $0$ olur.
- $R_s \leftarrow Q(R_{a_1}, \dots, R_{a_j})$ dört parça olur. Önce $u_0, \dots, u_q$ yazmaçları temizlenir ve $i = 1, \dots, j$ için $R_{a_i}$, $u_i$'ye kopyalanır. Sonra $Q$'nun komutları gelir. Her $r$ yazmacı $u_r$ olarak yeniden adlandırılır ve her atlama bloğun yerine göre kaydırılır. Bir $\mathrm{halt}$ ya da $Q$'nun dışına bir atlama $Q$'nun sonuna gider ve orada $u_0$, $R_s$'ye kopyalanır.

::: figure fig:rgm-macro {fig=f5-rgm-macro width=1.0}
$\mathrm{copy}(1, 2)$ makrosu ve yerine geçtiği dokuz komut. Program $R_0$, $R_1$ ve $R_2$'nin adını anıyor. Açılım, hiç artırılmayan $z = R_3$ ve $t = R_4$ yeni yazmaçlarını alır. 1 ve 2 numaralı komutlar $R_2$'yi boşaltır, 3'ten 6'ya kadar olan komutlar $R_1$'i $R_2$'ye ve $R_4$'e taşır, 7'den 9'a kadar olan komutlar $R_4$'ü $R_1$'e geri taşır. “Git”, $\mathrm{dec}(3, \cdot)$'tür.
:::

Bir makronun bloğu bir adımdan fazlasına mal olur. $R_r$, $x$ ve $R_s$, $y$ tutuyorsa $\mathrm{clear}(s)$ $2y + 1$ adım alır. $\mathrm{copy}(r, s)$ ise $(2y + 1) + (4x + 1) + (3x + 1) = 2y + 7x + 3$ adım alır. $x = 3$ ve $y = 2$ için bu $28$ adımdır. Bir çağrının maliyeti, temizleme ve kopyalama adımları, $Q$'nun çalışmasının adımları ve değerin kopyalanmasıdır.

## Açıcı

Açılımın kendisi, çıktısı bir program olan bir algoritmadır. Her satırın yerine bloğunu koyar, sonra her bloğun nerede başladığını hesaplar, sonra bir satıra giden her atlamayı o satırın bloğunun başına yönlendirir.

::: algorithm alg:rgm-expand (Bir makro programı açmak)
1. girdi: bir $L_1, \dots, L_n$ makro programı; $m$, programın adını andığı en büyük yazmaç olsun, girdilerinin sayısı daha büyükse o sayı olsun
2. $z \leftarrow m + 1$, $t \leftarrow m + 2$ ve çağrıların yeni yazmaçları $m + 3$'ten başlasın
3. $j = 1, \dots, n$ için: $B_j$, $L_j$ satırının bloğu olsun; makro programın satırlarına yapılan atlamalar bu şekilde, blok içindeki atlamalar ise bloktaki yerleriyle işaretlensin
4. $a_1 \leftarrow 1$ ve $j = 1, \dots, n$ için $a_{j + 1} \leftarrow a_j + |B_j|$ olsun; böylece $B_j$, $a_j$ numaralı komutta başlar
5. her blokta, $k$ numaralı satıra yapılan atlamayı $1 \le k \le n$ ise $a_k$'ye, aksi hâlde $a_{n + 1}$'e yapılan atlamayla değiştirin
6. her $B_j$ bloğunda, $B_j$'nin $i$ numaralı yerine yapılan atlamayı $a_j + i$'ye yapılan atlamayla değiştirin
7. $B_1 B_2 \dots B_n$ programını döndürün
:::

Paketin `ExpandK` fonksiyonu, girdi sayısı verildiğinde bunu gerçekleştirir. 3. adımın blokları için `clearBlock`, `copyBlock` ve `callBlock` kullanılır. `Expand`, adı anılan yazmaçların ötesinde girdi olmayan durumdur.

::: proposition prop:rgm-macro (Makrolar) {lean="none: this library has no programs with macros yet"}
1. Her $M$ makro programı için, @alg:rgm-expand algoritmasının $\operatorname{Expand}(M)$ programı, $M$'nin yazmaçları üzerinde aynı çalışmaları yapar. Her girdide ancak ve ancak $M$ duruyorsa durur. O zaman $M$'nin adını andığı yazmaçlar her iki program için de aynı sayıları tutar.
2. Bu yüzden bir makro programla hesaplanan her kısmi fonksiyon hesaplanabilirdir. Özellikle $f \colon \mathbb{N}^j \rightharpoonup \mathbb{N}$ ve $g_1, \dots, g_j \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ hesaplanabilirse $x \mapsto f(g_1(x), \dots, g_j(x))$ bileşkesi de hesaplanabilirdir. Bu bileşke, tüm $g_i(x)$ tanımlı olduğunda ve $f$, değerlerinin demetinde tanımlı olduğunda $x$'te tanımlıdır.
:::

::: proof
1. $\operatorname{Expand}(M)$'nin bir konfigürasyonuna, sıradaki komutu bir $a_j$ blok başı ya da $a_{n + 1}$ olduğunda ve $R_z = R_t = 0$ olduğunda *temiz* diyelim. $z$ yazmacı hiç artırılmaz, bu yüzden baştan sona $0$ tutar. $t$'yi kullanan her blok onu $0$'da bırakır. Temiz bir konfigürasyonda başlayan bir bloğun, satırının $R_0, \dots, R_m$ yazmaçlarına yaptığı şeyi yaptığını satır satır kontrol ederiz. Blok sonra, $M$'nin bir sonraki gittiği satırın bloğunun başında temiz bir konfigürasyonda biter. Bir komut ve goto için bu tanımın kendisidir. clear ve copy için yukarıdaki döngülerin sayımıdır. Bir çağrı için blok önce $u_0, \dots, u_q$ yazmaçlarını temizler. Böylece $Q$'nun yeniden adlandırılmış kopyası, girdisi $u_1, \dots, u_j$ içinde ve diğer yazmaçlarında $0$ olacak şekilde başlar, tıpkı $Q$'nun bir çalışması gibi. Adımları bu durumda $Q$'nun çalışmasının yeniden adlandırılmış adımlarıdır, dolayısıyla o çalışma durmuyorsa blok da sonsuza kadar sürer. Çalışma durduğunda blok değeri $R_s$'ye kopyalar. Gerçekleştirilen satır sayısı üzerinden tümevarımla, $\operatorname{Expand}(M)$'nin çalışması $M$'nin çalışmasıyla satır satır eşleşen temiz konfigürasyonlardan geçer. $M$, $1, \dots, n$ dışında bir satıra gittiğinde ya da $\mathrm{halt}$ ile karşılaştığında $\operatorname{Expand}(M)$ de $a_{n + 1}$'e atlar ya da $\mathrm{halt}$ ile karşılaşır ve durur.
2. İlk cümle, değer her iki çalışmada da $R_0$'da olduğu için 1. maddeden çıkar. Bileşke için $G_1, \dots, G_j$ ve $F$, sırasıyla $g_1, \dots, g_j$ ve $f$'yi hesaplayan programlar olsun. Şu makro program
$$ R_{k + 1} \leftarrow G_1(R_1, \dots, R_k),\ \dots,\ R_{k + j} \leftarrow G_j(R_1, \dots, R_k),\ R_0 \leftarrow F(R_{k + 1}, \dots, R_{k + j}),\ \mathrm{halt} $$
$g_i(x)$ değerlerinden en az biri tanımsız olduğunda sonsuza kadar çalışır. Aksi hâlde $f(g_1(x), \dots, g_j(x))$ tanımlıysa $R_0$'da bu değerle durur, tanımsızsa sonsuza kadar çalışır.
:::

Paketin `TestExpand` testi birçok makro programı iki yoldan çalıştırır: her satırı anlamına göre gerçekleştiren `RunMacro` ile ve açılım üzerinde `Run` ile. Sonunda yazmaçları karşılaştırır.

## Akış şemaları

Bir akış şeması, bir programı oklarla bağlanmış kutular olarak çizer. Her $\mathrm{dec}$ için iki çıkışlı bir test kutusu, her $\mathrm{inc}$ dizisi için ve her makro için bir kutu vardır. Her “devam et” ve her atlama için bir ok bulunur. @fig:rgm-flowchart, Mult'un akış şemasıdır. Programın bir döngüsü bir ok çevrimidir. @prop:rgm-mult önermesinin ispatı her çevrimin adımlarını bir kez sayar ve tur sayısıyla çarpar. Akış şemaları 1940'ların bilgisayarları için program yazmanın ilk yoluydu ve kısa bir programın döngülerini okumanın hâlâ en hızlı yoludur.

Örneğin $x \mapsto x^2$ karesi, $R_0 \leftarrow \mathrm{Mult}(R_1, R_1)$, $\mathrm{halt}$ makro programıyla hesaplanabilirdir. Akış şeması iki kutudur ve açılımı, kimsenin yazmasına gerek olmayan birkaç düzine komutluk bir programdır.

::: check chk:rgm-macros
1. $\mathrm{clear}(1), \mathrm{inc}(1), \mathrm{halt}$ makro programını sade komutlara açın. Hangi yazmaçları kullanıyor?
2. $\mathrm{copy}(r, s)$ açılımı neden $t$ geçici yazmacına ihtiyaç duyar? “$R_r$'yi $R_s$'ye taşı” ile ne ters gider?
3. Çağrı bloğu, $u_0, \dots, u_q$ yazmaçlarını neden yalnızca çalışmanın başında bir kez değil, her başladığında temizler?
:::

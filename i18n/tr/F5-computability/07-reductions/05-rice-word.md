---
title: Kelimeler, gruplar ve karolar
source: content/F5-computability/07-reductions/05-rice-word.md
source_hash: "8c7d36b3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1914 yılında Axel Thue, verilen bir değiştirme listesiyle iki kelimenin birbirine dönüştürülüp dönüştürülemeyeceğine karar veren bir yöntem istedi. Bu soru durma probleminden eskidir ve cebirden gelir. Post ve Markov soruyu 1947'de, ikisi de Turing makineleriyle yanıtladı.

::: definition def:rice-thue-system (Thue sistemi, kelime problemi)
$\Sigma$ sonlu bir alfabe olsun.

1. *Yarı Thue sistemi*, $u \to v$ biçiminde sonlu bir kurallar kümesidir. Burada $u$ ve $v$, $\Sigma$ üzerinde kelimelerdir. $x u y$ kelimesi tek adımda $x v y$ kelimesine *yeniden yazılır*. $x \Rightarrow^* y$ ise $y$'nin $x$'ten sonlu sayıda adımla elde edildiği anlamına gelir.
2. **Thue sistemi** (Thue system) kurallarını iki yönde de kullanır. Bir kurala ya da ters çevrilmiş bir kurala dayanan adımlardan oluşan bir zincir $x$'ten $y$'ye götürüyorsa, iki kelime *denktir* ve $x \sim y$ yazılır.
3. **Yarı gruplar için kelime problemi** (word problem for semigroups) bir Thue sistemi ve iki kelime $x$ ile $y$ için $x \sim y$ olup olmadığını sorar.
:::

::: lean def:rice-thue-system
:::

$\sim$ bağıntısı bir denklik bağıntısıdır ve $x \sim y$ ise $z x z' \sim z y z'$ olur. Bu yüzden boş olmayan kelimelerin sınıfları, art arda ekleme altında bir yarı grup oluşturur. Bu yarı grubun üreteçleri $\Sigma$, bağıntıları $u = v$ biçimindedir. Sonlu sunulmuş her yarı grup bu biçimde ortaya çıkar ve $x \sim y$, $x$ ile $y$'nin aynı eleman olduğunu söyler.

## Bir makinenin sistemi

$M$, hiç satırı olmayan bir $h$ durumuna sahip bir Turing makinesi olsun. Durumları ve şerit simgeleri $[$ ve $]$ dışındaki harfler olsun. $u\,q\,v$ konfigürasyonunu $[u q v]$ kelimesi olarak yazın. $T_M$ sisteminin kuralları şunlardır:

1. $h$ dışındaki her $q$ durumu için $q] \to q \sqcup]$. Bu kural, kafaya sağ uçta okuyacağı bir boşluk verir;
2. $q, a \mapsto b, \mathrm{R}, p$ biçimindeki her satır için $q a \to b p$;
3. $q, a \mapsto b, \mathrm{L}, p$ biçimindeki her satır ve her $c$ şerit simgesi için $c q a \to p c b$, ayrıca $[q a \to [p \sqcup b$;
4. her $a$ şerit simgesi için $h a \to h$ ve $a h] \to h]$. Bu kurallar $h$'ye girilince şeridi siler.

Her kuralın her iki yanında tek bir durum vardır, bu yüzden $[q_0 w]$'dan bir zincirle ulaşılan her kelimede tek bir durum bulunur. Böyle bir kelimede en çok bir kural, tek bir yerde uygulanır. 1'den 3'e kadar olan kurallar $q \ne h$ durumuna ve yanındaki harflere bakar ve $M$'nin $q$ ile okuduğu harf için en çok bir satırı vardır. $h$ durumunda $h a \to h$ kuralı $h$'den sonra bir harf ister, $a h] \to h]$ kuralı ise $h$'nin sonda olmasını ister. Böylece $T_M$ yarı Thue sistemi bu kelimeler üzerinde *deterministiktir*: $[q_0 w]$'dan başlayarak, sağ uca boşluklar eklenmiş hâlde $M$'nin çalışmasını izler. Çalışma $h$'ye girerse, şeridi $[h]$'ye kadar siler. Go dilindeki `ThueFromTM` fonksiyonu $T_M$'yi kurar, `Derive` ise kurallarını uygular. İki durumlu meşgul kunduz $\mathrm{BB}_2$ için $T_M$'nin $14$ kuralı vardır ve @fig:rice-thue türetimi gösterir.

::: figure fig:rice-thue {fig=f5-rice-thue width=1.0}
İki durumlu meşgul kunduzun sisteminde $[A]$'dan $[H]$'nin türetimi. Her ok bir kuraldır ve adı solunda yazılıdır: $A] \to A \sqcup]$ ve $B] \to B \sqcup]$ kuralları bir boşluk ekler, makinenin satırları adımları yapar, $H$'nin kuralları şeridi siler. Makinenin attığı adımlar $12$ adımın $6$'sıdır.
:::

::: theorem thm:rice-word-semigroups (Post, Markov) {lean="none: the proof needs the coding of machine runs by rewriting rules, and it is long"}
Öyle bir $T$ Thue sistemi vardır ki $K \le_m \{ \pi(x, y) : x \sim y \text{ şu sistemde: } T \}$ olur. Burada kelimeler sayılarla kodlanmıştır. Yani yarı gruplar için kelime problemi, sabit tek bir sonlu sunulmuş yarı grup için bile karar verilebilir değildir.
:::

::: proof
$M_K$, @thm:rice-pcp teoreminin ispatındaki makine olsun. $M_K$, $1^e$ girdisinde ancak ve ancak $e \in K$ ise hiç satırı olmayan $h$ durumuna girer. $T = T_{M_K}$ olsun. $e \mapsto ([q_0 1^e], [h])$ dönüşümü hesaplanabilirdir. Ancak ve ancak $M_K$, $1^e$ girdisinde $h$'ye girerse $[q_0 1^e] \sim [h]$ olduğunu gösteririz.

Çalışma $h$'ye girerse, kurallar yukarıda anlatıldığı gibi $[q_0 1^e]$'den $[h]$'yi türetir. Tersine, $x_0 = [q_0 1^e], x_1, \dots, x_n = [h]$ en kısa bir zincir olsun. Bir adımın geriye gittiğini, yani $x_i$'den $x_{i + 1}$'e ters çevrilmiş bir kuralla geçildiğini, böylece $x_{i + 1} \to x_i$ olduğunu varsayalım. Böyle son $i$'yi alın. $[h]$'ye hiçbir kural uygulanmaz, bu yüzden $i + 1 < n$ olur ve $x_{i + 1} \to x_{i + 2}$ ileri bir adımdır. $x_{i + 1}$'de tek bir durum olduğundan ona en çok bir kural uygulanır, dolayısıyla $x_i = x_{i + 2}$ olur. O zaman $x_{i + 1}$ ve $x_{i + 2}$ zincirden çıkarılabilir. Bu, zincirin seçimiyle çelişir. Demek ki her adım ileri gider ve zincir, $[q_0 1^e]$'den başlayan deterministik türetimdir. Zincir, $h$ görünene kadar $M_K$'nin çalışmasını izler ve $h$ gerçekten görünür: $[h]$ içinde.
:::

Post'un ispatı, deterministikliğin neden önemli olduğunu gösterir. Bir zincir ileri geri gidebilir ve her geri adımın iptal edilebilmesini yalnızca deterministiklik sağlar. $[A] \sim [H]$ ilişkisini, Go dilindeki `Equal` fonksiyonuyla $9$ harfe kadar olan kelimeler üzerinde arayarak denemek, @fig:rice-thue içindeki zinciri yeniden bulur.

Gruplarda bağıntılar tanım gereğince iki yönde geçerlidir ve her üretecin bir tersi vardır. O zaman makinenin bir grup içinde simüle edilmesi gerekir ve bu çok daha zordur.

::: theorem thm:rice-word-groups (Novikov, Boone; ispatsız) {lean="none: the book states this result without a proof"}
Sonlu sayıda üreteci ve sonlu sayıda bağıntısı olan, kelime problemi karar verilemeyen bir grup vardır.
:::

Novikov 1955'te bir ispat yayımladı, Boone ise 1959'da farklı bir ispat yayımladı.

## Karolar

**Wang karosu** (Wang tile), her kenarında bir renk bulunan bir birim karedir. Sonlu bir karo kümesi verildiğinde bir bölgenin *döşemesi*, her birim kareye bir karonun bir kopyasını çevirmeden yerleştirir. Bir kenarı paylaşan iki karo bu kenara aynı rengi vermelidir. Hao Wang 1961'de, bir karo kümesinin bütün düzlemi döşeyip döşemediğine karar veren bir yöntem olup olmadığını sordu.

@fig:rice-wang içindeki karolar ikili bir elde ekler. Güney rengi $b$ ve doğu rengi $c$ olan karonun kuzey rengi $b \oplus c$, yani $2$ modülünde toplamdır. Batı rengi $b \wedge c$, yani eldedir. Alt satırda $0000$ varsa ve her sağ kenar $1$ eldesi getiriyorsa, altta $0$'dan başlayarak sayılan $r$ satırının kuzey kenarları ikili olarak $r + 1$'i yazar, yani döşeme sayar. Go dilindeki `Tiling` fonksiyonu geri izlemeyle arar ve bu $8$ satırlık döşemenin bu kenarlıkla tek döşeme olduğunu kontrol eder.

::: figure fig:rice-wang {fig=f5-rice-wang width=1.0}
Solda, kenarlarında $0$ ve $1$ renkleri bulunan dört sayaç karosu. Sağda, alt kenarı $0000$ ve sağda eldesi $1$ olan, her biri $4$ karodan oluşan $8$ satırın tek döşemesi. Her satır altındaki sayıya $1$ ekler ve satırlar alttan yukarı $1$'den $8$'e kadar okunur.
:::

::: algorithm alg:rice-wang (Bir dikdörtgeni döşeyin)
1. girdi: bir karo kümesi, $m$ satırlı ve $n$ sütunlu bir dikdörtgen ve varsa alt ile sağ kenarlarındaki renkler
2. hücreleri alttan başlayarak satır satır, sağdan sola birer birer doldurun
3. her hücre için, altındaki ve sağındaki hücreyle ya da kenarlıkla uyuşan her karoyu deneyin; sonraki hücreyi doldurun, sonra geri alıp sıradaki karoyu deneyin
4. bulunan döşemeleri döndürün
:::

Düzlemin bir döşemesi her karenin bir döşemesini verir. Tersine, kenarı $2n + 1$ olan her karenin bir döşemesi olsun. O zaman düzlemin de bir döşemesi vardır: orijin çevresindeki karelerin döşemeleri, her düğümde sonlu sayıda dalı olan sonsuz bir ağaç oluşturur ve König lemması sonsuz bir yol verir. Yani düzlemi döşemeyen bir karo kümesi bir karede başarısız olur ve kareler üzerinde yapılan bir arama bunu bulur. Düzlemi döşemeyen kümeler listelenebilirdir.

::: theorem thm:rice-tiling (Berger; ispatsız) {lean="none: the book states this result without a proof"}
Sonlu Wang karosu kümelerinin düzlemi döşeyip döşemediğine, bütün kümeler için karar veren bir algoritma yoktur.
:::

Wang, düzlemi döşeyen her kümenin onu periyodik olarak da döşemesi durumunda problemin karar verilebilir olacağını göstermişti. Berger teoremi 1966'da durma probleminden bir indirgemeyle ispatladı ve bununla düzlemi döşeyen ama periyodik olarak döşemeyen bir karo kümesi buldu.

::: check chk:rice-word
1. $ab \to \varepsilon$ ve $ba \to \varepsilon$ kurallarına sahip Thue sisteminde, $\varepsilon$ boş kelime olmak üzere, $abba \sim aabb$ midir? Sınıflar hangi grubu oluşturur?
2. Meşgul kunduz için $T_M$'nin hangi kuralı $[1 B 1 1 1]$'i $[1 1 H 1 1]$'e götürür?
3. Sayaç karoları, alt kenarı $0000$ ve her sağ kenarında eldesi $0$ olan $8$ satırlık bir dikdörtgeni döşeyebilir mi? Böyle kaç döşeme vardır?
:::

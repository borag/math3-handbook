---
title: Bir gönderici ve iki alıcı
source: content/P5-information-theory/12-multiuser-channels/06-mbch-broadcast.md
source_hash: "f135109c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi okları ters çevirin. Bir verici gönderir ve iki alıcı aynı sinyali dinler. Yakındaki alıcı onu iyi, uzaktaki kötü duyar. Her biri kendi mesajını bekler. Gönderici ikisine aynı anda ne kadar şey söyleyebilir?

::: definition def:mbch-broadcast (Yayın kanalı) {lean="none: not in Mathlib"}
Ayrık belleksiz bir **yayın kanalı** (broadcast channel), her $x \in \mathcal{X}$ için $\sum_{y, z} W(y, z \mid x) = 1$ olan bir $W(y, z \mid x) \ge 0$ tablosudur. Bir $x^n$ girdi kelimesi verildiğinde $(Y_i, Z_i)$ çiftleri bağımsızdır ve $(Y_i, Z_i)$'nin dağılımı $W(\cdot \mid x_i)$'dir. Alıcı 1, $Y^n$'yi; alıcı 2, $Z^n$'yi görür.

Bir $(n, M_1, M_2)$ kodunun her mesaj çifti için bir $x^n(m_1, m_2)$ kelimesi, $Y^n$'den $\hat m_1$ yapan bir çözücüsü ve $Z^n$'den $\hat m_2$ yapan bir çözücüsü vardır. Bir çözücü 0 değeriyle vazgeçebilir. Mesajlar bağımsızdır ve düzgün dağılır; ortalama hata $e = \mathbb{P}(\hat m_1 \ne m_1 \text{ ya da } \hat m_2 \ne m_2)$'dir. Ulaşılabilir çiftler ve *kapasite bölgesi* @def:mbch-mac içindeki gibi tanımlanır.
:::

Burada gönderici iki mesajı da bilir, demek ki kelime ikisine de bağlı olabilir. Alıcılar birbirleriyle konuşmaz. Daha önceki gibi, kodlar zaman paylaşımına izin verir: iki çift ulaşılabilirse bunların her ortalaması bölgededir. Demek ki bölge dışbükeydir.

::: example ex:mbch-same-receiver (Eşit iki alıcı)
$Z = Y$ ve $C$, $Y$'ye giden kanalın kapasitesi olsun. Her alıcı ötekinin çözücüsünü kullanabilirdi. Demek ki iki mesaj da $Y^n$'den $e$ hatasıyla okunabilir ve çift, $M_1 M_2$ mesajı olan, tek alıcı için bir koddur. Yalnızca bir harfi olan ikinci bir gönderici ekleyin. O zaman @thm:mbch-mac-converse her ulaşılabilir çift için $R_1 + R_2 \le C$ verir. Sırayla konuşmak $R_1 + R_2 < C$ olan her çifte ulaşır ve bölge bir üçgendir.
:::

Genel olarak $C_1$ ve $C_2$, $Y$'ye ve $Z$'ye giden iki kanalın kapasiteleri olsun. Sırayla konuşmak, $(C_1, 0)$'dan $(0, C_2)$'ye giden doğrunun altındaki bütün çiftleri verir. Gürültüleri farklı iki ikili simetrik kanal için daha fazlasının olanaklı olduğunu göreceğiz. İki silinti kanalı için olanaklı değildir (@exr:mbch-erasure-receivers).

## Yalnızca iki marjinal önemlidir

::: proposition prop:mbch-marginals (Ortak gürültünün önemi yoktur) {lean="none: not in Mathlib"}
$W$ ve $W'$, marjinalleri aynı olan iki yayın kanalı olsun: bütün $x, y, z$ için $\sum_z W(y, z \mid x) = \sum_z W'(y, z \mid x)$ ve $\sum_y W(y, z \mid x) = \sum_y W'(y, z \mid x)$. O zaman kapasite bölgeleri aynıdır.
:::

::: proof
İki kanal için aynı kodu kullanın. $e_1 = \mathbb{P}(\hat m_1 \ne m_1)$ ve $e_2 = \mathbb{P}(\hat m_2 \ne m_2)$ olsun. $e_1$ sayısı yalnızca, her girdi kelimesi için $Y^n$'nin dağılımına bağlıdır. Bu dağılım $\sum_z W(y_i, z \mid x_i)$ dağılımlarının çarpımıdır, demek ki $e_1$, $W$ ve $W'$ için aynıdır. $e_2$ için de aynısı geçerlidir. Ayrıca birleşim sınırı gereğince
$$ \max(e_1, e_2) \le e \le e_1 + e_2 $$ {#eq:mbch-two-errors}
olur. Demek ki $e$ bir kanal için ancak ve ancak öteki için 0'a yakınsıyorsa 0'a yakınsar.
:::

## Bir alıcı ötekinin gürültülü bir kopyasıysa

::: definition def:mbch-degraded (Bozunmuş yayın kanalı) {lean="none: not in Mathlib"}
Aşağıdaki eşitliği sağlayan bir $V(z \mid y)$ kanalı varsa bir yayın kanalı *fiziksel olarak bozunmuş*tur:
$$ W(y, z \mid x) = W_1(y \mid x) \, V(z \mid y) \qquad \text{şunların her biri için: } x, y, z , $$ {#eq:mbch-physically}
burada $W_1$, $Y$'nin marjinalidir. $W_1$ ve $W_2$ marjinalleri bir $V$ kanalı için aşağıdaki daha zayıf koşulu sağlıyorsa yayın kanalına **bozunmuş yayın kanalı** (degraded broadcast channel) denir:
$$ W_2(z \mid x) = \sum_y W_1(y \mid x) \, V(z \mid y) \qquad \text{şunların her biri için: } x, z $$ {#eq:mbch-degraded}
O zaman alıcı 1'e *güçlü*, alıcı 2'ye *zayıf* alıcı denir.
:::

Birçok kitap ikinci kavrama “stokastik olarak bozunmuş” der. Fiziksel olarak bozunmuş bir kanalda $X \to Y \to Z$, $X$'in her dağılımı için bir Markov üçlüsüdür. Uzaktaki alıcı, yakındakinin aldığının bir kopyasını, fazladan gürültüyle alır. Bozunmuş bir kanalda bu yalnızca olasılıklar için doğrudur: gerçek gürültüler herhangi bir ortak türden olabilir. @prop:mbch-marginals gereğince bölge bu farkı görmez. Demek ki her bozunmuş kanal için onun fiziksel olarak bozunmuş olduğunu varsayabiliriz ve varsayacağız. @fig:mbch-broadcast bu adımı gösteriyor.

::: figure fig:mbch-broadcast {fig=p5-mbch-broadcast width=1.0 panels=2}
Solda: bir göndericisi ve iki alıcısı olan bir yayın kanalı. Sağda: marjinalleri aynı olan, fiziksel olarak bozunmuş kanal. Zayıf $Z$ çıktısı, $Y$'den ikinci bir $V$ kanalıyla yapılır.
:::

::: example ex:mbch-two-bsc (İki ikili simetrik kanal)
$Y$'ye ve $Z$'ye giden kanallar, $0 \le p_1 < p_2 < \frac12$ olmak üzere, gürültüleri $p_1$ ve $p_2$ olan ikili simetrik kanallar olsun. Gürültüleri $p_1$ ve $q$ olan böyle iki kanal arka arkaya, gürültüsü $p_1 * q$ olan tek bir kanal gibi davranır. @eq:mutu-star gereğince $p_1 * q = p_2$ denklemi $(1 - 2 p_1)(1 - 2q) = 1 - 2 p_2$ demektir. Çözümü olan
$$ q = \frac{p_2 - p_1}{1 - 2 p_1} $$ {#eq:mbch-extra-noise}
sayısı $(0, \frac12)$ içindedir. Demek ki çift bozunmuştur. $p_1 = 0.05$ ve $p_2 = 0.2$ için fazladan gürültü $q = \frac16$'dır.

Gerçekte iki gürültü bağımsız olabilir, hatta birçok yerde eşit olabilir. Bölge bütün bu durumlar için aynıdır.
:::

::: example ex:mbch-not-degraded (Farklı şeyler duyan iki alıcı)
Girdi bir $x = (x', x'')$ bit çifti olsun. Alıcı 1, $x'$'yü; alıcı 2, $x''$'yü gürültüsüz görür. Hiçbir alıcı ötekinin gürültülü bir kopyası değildir. Bölge, tam $0 \le R_1, R_2 \le 1$ karesidir.
:::

::: check chk:mbch-broadcast
1. Neden $e \le e_1 + e_2$'dir? $e$ toplamdan ne kadar küçük olabilir?
2. $Z = Y$ olsun. Kanal fiziksel olarak bozunmuş mudur? $V$ nedir?
3. $Y$ ve $Z$'ye giden kanallar $p_1 = 0.1$ ve $p_2 = 0.26$ olan ikili simetrik kanallardır. $q$'yu bulun.
4. @ex:mbch-not-degraded içinde @eq:mbch-degraded neden hiçbir $V$ için sağlanmaz?
:::

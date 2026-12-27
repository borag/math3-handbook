---
title: Alıştırmalar
source: content/F9-forcing/12-forcing-proof-assistant/exercises.md
source_hash: "7adc9262"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Başka bir açıklama yapılmadıkça $\mathbb{B}$, $0 \ne 1$ olan bir tam Boole cebiridir; $\sigma$ ve $\tau$ ise @ex:fpax-membership içindeki adlardır.

::: exercise exr:fpax-tree-three {level=1}
$3 = \{0, 1, 2\}$ ordinalinin, her kümenin her elemanının tek bir dalının olduğu ağacını çizin. Bu ağacın kaç noktası vardır? $n$ ordinali için bu sayıyı tahmin edin ve tahmininizi ispatlayın.
:::

::: exercise exr:fpax-tree-one {level=1}
$\{0\}$ kümesi için, kökteki indis tipleri farklı olan iki ağaç verin. Bunların küme olarak eşit olduğunu tanımı kullanarak ispatlayın.
:::

::: exercise exr:fpax-reflexive {level=1}
$\{0, a, b, 1\}$ cebiri üzerinde $\rho = \{(\emptyset, a), (\check{1}, b)\}$ olsun. $\lVert \emptyset \in \rho \rVert$ ve $\lVert \check{1} \in \rho \rVert$ değerlerini hesaplayın. Sonra $\lVert \rho = \rho \rVert$ değerini tanımdan hesaplayın.
:::

::: exercise exr:fpax-pairing-data {level=1}
Çiftleme aksiyomunu, içeriden başlayarak sayılan sayılarla yazın. Sonra onu yalnızca $\forall$, $\neg$, $\leftrightarrow$ ve $\vee$ ile, yani $\exists$ olmadan yazın. Kaç niceleyicisi vardır?
:::

::: exercise exr:fpax-tree-ext {level=2}
Ağaçlar için genişleme aksiyomunu ispatlayın. Her $z$ ağacı, ancak ve ancak $y$'nin bir elemanı ise $x$'in bir elemanı oluyorsa, $x$ ve $y$ küme olarak eşittir.
:::

::: exercise exr:fpax-three-atoms {level=2}
$\mathbb{B}$, $\{1, 2, 3\}$ kümesinin bütün alt kümelerinin cebiri olsun. $\sigma = \{(\emptyset, \{1\})\}$ ve $\tau = \{(\emptyset, \{1, 2\}), (\sigma, \{2, 3\})\}$ olsun. $\lVert \sigma \in \tau \rVert$ ve $\lVert \emptyset \in \tau \rVert$ değerlerini hesaplayın. Sonucu üç dünyanın her birinde kontrol edin.
:::

::: exercise exr:fpax-eight-names {level=2}
Kısım 5.1'deki sekiz adı, koşulların yerine $\{0, a, b, 1\}$ kümesinin elemanlarını koyarak alın: $S \subseteq \{1, a, b\}$ için $\sigma_S = \{(\emptyset, s) : s \in S\}$ ve $\bar{S} = \bigvee S$ olsun. $\lVert \sigma_S = \sigma_T \rVert$ değerinin $(\bar{S} \Rightarrow \bar{T}) \wedge (\bar{T} \Rightarrow \bar{S})$ olduğunu gösterin. @prop:fpax-bvm-equality içindeki 1, 2 ve 3 numaralı maddeleri bu adlar için kontrol edin. $64$ ikilinin kaçı için değer $1$'dir?
:::

::: exercise exr:fpax-bounded {level=2}
@lem:fpax-bounded içindeki ikinci formülü ispatlayın. Sonra $\lVert \forall x \in \tau\ (x \in \sigma) \rVert$ değerini hesaplayın.
:::

::: exercise exr:fpax-supremum {level=2}
@prop:fpax-forcing-values önermesini ispatlayın. Önce $S \subseteq \mathbb{B}$ ve $v, w \in \mathbb{B}$ için şunları gösterin:

1. $e(p) \le \bigvee S$ olması için ancak ve ancak şu koşul sağlanmalıdır: en az bir $s \in S$ için $e(q) \le s$ olan bütün $q$'ların kümesi $p$'nin altında yoğundur;
2. $e(p) \le (v \Rightarrow w)$ olması için ancak ve ancak şu koşul sağlanmalıdır: $e(q) \le v$ olan her $q \le p$ için $e(q) \le w$ olur.
:::

::: exercise exr:fpax-union {level=2}
@thm:fpax-bvm-zfc içindeki birleşim adının doğru olduğunu ispatlayın. Tam Boole cebirlerinin hangi yasasını kullanıyorsunuz?
:::

::: exercise exr:fpax-maximum {level=2}
Maksimum ilkesini, yani @lem:fpax-maximum ile verilen lemmayı ispatlayın. $\lVert \varphi(\tau) \rVert$ değerlerini bir $(v_\xi)_{\xi < \lambda}$ listesi olarak yazın ve $a_\xi = v_\xi \wedge \neg \bigvee_{\eta < \xi} v_\eta$ elemanlarına bakın.
:::

::: exercise exr:fpax-con {level=2}
Lean, ZFC'nin tutarlı olduğunu `ZFSet.{0}` modeliyle ispatlar. Bu model hangi evrendedir? Bu neden @thm:inc-second ile çelişmez? O teorem, Lean'in tutarlılığının Lean içindeki bir ispatı hakkında ne söyler?
:::

::: exercise exr:fpax-atomic {level=3}
$\mathbb{B}$, boş olmayan bir $I$ kümesinin bütün alt kümelerinin cebiri olsun. $i \in I$ ve bir $\sigma$ adı için $\sigma_i = \{\pi_i : (\pi, A) \in \sigma,\ i \in A\}$ olsun. Her $\varphi$ formülü için şunu gösterin: $i \in \lVert \varphi(\sigma) \rVert$ ancak ve ancak $\varphi(\sigma_i)$ doğru ise sağlanır. CH'nin değeri nedir? Böyle bir cebir bağımsızlık için neden işe yaramaz?
:::

::: exercise exr:fpax-foundation {level=3}
Temel aksiyomunun değerinin $1$ olduğunu ispatlayın.
:::

::: exercise exr:fpax-ultrafilter {level=3}
$U$, $\mathbb{B}$ üzerinde bir ultrafiltre olsun. Adlar için, $\lVert \sigma = \tau \rVert \in U$ ise $\sigma \sim \tau$, $\lVert \sigma \in \tau \rVert \in U$ ise $\sigma \mathrel{E} \tau$ olsun. Bir cümlenin $(\mathbf{V}^{\mathbb{B}}, \sim, E)$ yapısında ancak ve ancak değeri $U$'nun elemanı ise doğru olduğunu gösterin. Maksimum ilkesini nerede kullanıyorsunuz? $E$ iyi temelli olmak zorunda mıdır?
:::

::: exercise exr:fpax-replacement {level=4 source=werner1997}
Bu alıştırma yönlendirmeli bir tartışmadır. $f$, $\mathcal{U}$ üzerindeki kümelerden $\mathcal{U}$ üzerindeki kümelere bir fonksiyon ve $x$, $(x_i)_{i : \alpha}$ ağacının kümesi olsun.

1. $f$'nin, ağaçlar üzerinde eşitliği koruyan bir $F$ fonksiyonundan geldiğini varsayın. $x$'in görüntüsünün $\mathcal{U}$ üzerinde bir küme olduğunu seçim kullanmadan ispatlayın.
2. Tip teorisinde, indis tipi $\mathcal{U}$ içinde olan aileler için seçim aksiyomunun bulunduğunu varsayın. $x$'in görüntüsünün *her* $f$ için bir küme olduğunu ispatlayın.
3. Seçim aksiyomu yoksa 2'deki akıl yürütme nerede durur?
4. Yeterli olan daha zayıf bir aksiyom arayın. Bu aksiyomun neyi seçmesi gerekir?
:::

::: exercise exr:fpax-table {level=2 compute=true}
$\{0, a, b, 1\}$ cebirini alın. $N_1$, $v \in \mathbb{B}$ olmak üzere $\{(\emptyset, v)\}$ adlarının kümesi, $N_2$ de $N_1$'den $\mathbb{B}$'ye giden ve ad olarak okunan fonksiyonların kümesi olsun. Böylece $N_2$ kümesinde $256$ ad vardır. $N_2$'den alınan bütün ikililer için $\lVert \sigma = \tau \rVert$ değerini hesaplayın. Her değer kaç kez ortaya çıkar? $\lVert \sigma = \tau \rVert = 1$ bağıntısı $N_2$'yi kaç sınıfa ayırır? Bu sayıyı açıklayın.
:::

::: exercise exr:fpax-delta-pairs {level=2 lean=true}
Δ-sistemi lemmasını, iki elemanlı kümelerden oluşan sayılamaz bir aile için önce kâğıt üzerinde, sonra Lean'de ispatlayın. `delta_system` kullanmayın.
:::

## Konuşalım

- *Bir arkadaşınıza açıklayın.* Bir bilgisayar bir ispatı kontrol ederken neyi kontrol eder ve bir insanın yine de neyi okuması gerekir?
- Bir hakeme, 80 sayfalık bir ispat içeren bir makale ve Lean'de yazılmış, derlenen bir dosya geliyor. Hakem ne yapmalıdır?
- *Öğretin.* $\mathbb{B} = \{0, a, b, 1\}$ cebirini ve iki gruba ayrılmış bir sınıfı alın. Gruplardan biri $a$ dünyasında, öbürü $b$ dünyasında çalışsın. Her ikisine aynı adları verin ve kümelerini karşılaştırmalarını isteyin.
- Easton teoreminin bir ispat asistanındaki ispatı için iki yoldan hangisini seçerdiniz ve neden?

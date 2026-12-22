---
title: Transversallar
source: content/N4-ordinary-differential-equations/12-poincare-bendixson/03-pbt-transversals.md
source_hash: "1964763a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlem, teoriye tek bir olgu aracılığıyla girer: bir doğru parçasını iki kez kesen bir yörünge düzlemi ikiye böler ve geri dönüp onu kesemez. Bu kısım bu olguyu Jordan eğri teoremiyle ispatlar. Araç, alanın her yerde aynı yönde kestiği kısa bir doğru parçasıdır.

## Alanın kestiği doğru parçaları

::: definition def:pbt-transversal (Transversal)
$\mathbf{p} \in W$ olsun ve $\mathbf{v} \in \mathbb{R}^2$ bir birim vektör olsun. $a < b$ olmak üzere $L = \{ \mathbf{p} + s \mathbf{v} : a < s < b \}$ açık doğru parçasının kapanışı $\bar L$, $W$ içinde yer alıyorsa ve $\bar L$ üzerindeki hiçbir $\mathbf{x}$ noktasında $\mathbf{f}(\mathbf{x})$, $\mathbf{v}$'ye paralel değilse bu doğru parçasına **transversal** denir. Özel olarak $\mathbf{f}$'nin $\bar L$ üzerinde sıfırı yoktur.
:::

::: lean def:pbt-transversal
:::

$\mathbf{n}$, $\mathbf{v}$'nin bir birim normali olsun. $\mathbf{n} \cdot \mathbf{f}$ fonksiyonu süreklidir ve bağlantılı olan $\bar L$ doğru parçası üzerinde sıfır değeri almaz, dolayısıyla orada tek bir işarete sahiptir. $\mathbf{n}$'yi $\bar L$ üzerinde $\mathbf{n} \cdot \mathbf{f} > 0$ olacak biçimde seçeriz. $\{ \mathbf{n} \cdot (\mathbf{x} - \mathbf{p}) > 0 \}$ açık yarı düzlemine $L$'nin *artı tarafı*, diğerine *eksi tarafı* deriz. Bir çözüm boyunca $\frac{d}{dt} \, \mathbf{n} \cdot (\mathbf{x}(t) - \mathbf{p}) = \mathbf{n} \cdot \mathbf{f}(\mathbf{x}(t))$ olur ve bu, $\mathbf{x}(t) \in \bar L$ iken pozitiftir. Böylece $L$ ile kesişen her yörünge onu eksi taraftan artı tarafa doğru keser.

Denge noktası olmayan her $\mathbf{z}$ noktası bir transversal üzerinde yer alır. $\mathbf{n} = \mathbf{f}(\mathbf{z}) / \lVert \mathbf{f}(\mathbf{z}) \rVert$ alın ve $\mathbf{v}$'yi ona dik seçin. O zaman $\mathbf{n} \cdot \mathbf{f}(\mathbf{z}) > 0$ olur ve süreklilikten, yeterince küçük bir $\delta > 0$ için $\{ \mathbf{z} + s \mathbf{v} : |s| \le \delta \}$ kapalı doğru parçası üzerinde $\mathbf{n} \cdot \mathbf{f} > 0$ olur.

## Akış kutuları

Bir transversalın bir noktası yakınında akış, hepsi $L$'yi aynı yönde kesen paralel doğrular ailesine benzer.

::: lemma lem:pbt-flow-box (Akış kutusu)
$L = \{ \mathbf{p} + s \mathbf{v} : a < s < b \}$ bir transversal olsun ve $a < s_0 < b$ olsun. Yeterince küçük her $\delta > 0$ için $\Psi(s, u) = \varphi_u(\mathbf{p} + s \mathbf{v})$ dönüşümü, $R = (s_0 - \delta, s_0 + \delta) \times (-\delta, \delta)$ dikdörtgeninden $\mathbf{q}_0 = \mathbf{p} + s_0 \mathbf{v}$ noktasının açık bir $U$ komşuluğuna giden $C^1$ sınıfından bir difeomorfizmadır. $R$'nin $u = 0$ doğru parçasını $L$ içine, $u > 0$ yarısını ise $L$'nin artı tarafına gönderir. $R$'nin düşey doğrularını, $u$ arttıkça izlenen yörünge parçalarına gönderir. Ayrıca:

1. Bir çözümün $L$ ile karşılaştığı zamanlar yalıtılmıştır: böyle her zamanın, başka hiçbirini içermeyen bir komşuluğu vardır.
2. $t_k \to \infty$ olan zamanlar için $\varphi_{t_k}(\boldsymbol{\xi}) \to \mathbf{q}_0$ ise, $\varphi_{t_k'}(\boldsymbol{\xi}) \in L$ ve $\varphi_{t_k'}(\boldsymbol{\xi}) \to \mathbf{q}_0$ olacak biçimde $t_k' \to \infty$ zamanları vardır.
:::

::: proof
Akış, açık tanım kümesi üzerinde $C^1$ sınıfındandır (@thm:dep-differentiable), dolayısıyla $\Psi$, $(s_0, 0)$ yakınında $C^1$ sınıfındandır. $(s_0, 0)$ noktasındaki kısmi türevleri $\partial_s \Psi = \mathbf{v}$ ve $\partial_u \Psi = \mathbf{f}(\mathbf{q}_0)$'dır. $L$ bir transversal olduğundan bunlar doğrusal bağımsızdır. Ters fonksiyon teoremi (@thm:inverse-function), $(s_0, 0)$ noktasının, küçük bir $R$ dikdörtgenini içeren ve $\Psi$'nin açık bir kümeye difeomorfizma olduğu bir komşuluğunu verir. $\delta$'yı ayrıca, $\Psi(s, u)$ ancak ve ancak $u > 0$ iken $L$'nin artı tarafında olacak kadar küçük alırız. Bu doğrudur, çünkü $(s_0, 0)$ yakınında $\frac{\partial}{\partial u} \mathbf{n} \cdot (\Psi(s, u) - \mathbf{p}) = \mathbf{n} \cdot \mathbf{f}(\Psi(s, u)) > 0$ olur ve fonksiyon $u = 0$ için sıfırdır. Doğrularla ilgili ifadeler $\Psi$'nin tanımından ve akış özelliğinden gelir.

Madde 1 için $\varphi_{t_0}(\boldsymbol{\xi}) \in L$ olsun. $g(t) = \mathbf{n} \cdot (\varphi_t(\boldsymbol{\xi}) - \mathbf{p})$ fonksiyonu $t_0$'da sıfır olur ve $g'(t_0) = \mathbf{n} \cdot \mathbf{f}(\varphi_{t_0}(\boldsymbol{\xi})) > 0$'dır. Dolayısıyla $g$, $t_0$'ın delinmiş bir komşuluğunda sıfırdan farklıdır ve $L$'den geçen doğrunun başka bir kesişimi orada oluşmaz.

Madde 2 için büyük $k$ değerlerinde $\mathbf{x}_k = \varphi_{t_k}(\boldsymbol{\xi})$, $U$ içinde yer alır. $\mathbf{x}_k = \Psi(s_k, u_k)$ yazın. $\Psi^{-1}$ sürekli olduğundan $(s_k, u_k) \to (s_0, 0)$ olur. O zaman $\varphi_{-u_k}(\mathbf{x}_k) = \mathbf{p} + s_k \mathbf{v} \in L$ olur ve $t_k' = t_k - u_k$ alırız.
:::

@fig:pbt-transversal, van der Pol sisteminin bir akış kutusunu ve bir yörüngenin bir transversalla kesişimlerini gösteriyor. (b) panelindeki kesişimler sırayla dışa doğru ilerler ve bir sonraki kısım bunun her zaman olduğunu ispatlar.

::: figure fig:pbt-transversal {fig=n4-pbt-transversal panels=2 width=1.0}
$\mu = 0.2$ için van der Pol sisteminin @eq:pbt-van-der-pol transversalları. (a) $\mathbf{z} = (1, 1)$ noktasında bir akış kutusu: $L$ doğru parçası (vurgu renginde) $\mathbf{f}(\mathbf{z}) = (1, -1)$'e diktir ve alan (oklar) ile yakındaki yörüngeler onu aynı yönde keser. (b) $(0.3, 0)$ noktasından çıkan yörünge, pozitif $x$ eksenini $x = 0.548, 0.941, 1.409, 1.759$ olan $\mathbf{q}_1, \mathbf{q}_2, \dots$ noktalarında, artan sırayla keser.
:::

## Kesişimler monotondur

Bir $L$ transversalı, $s$ parametresiyle sıralanır. $\mathbf{q}_2$'nin parametresi $\mathbf{q}_1$ ile $\mathbf{q}_3$'ün parametreleri arasında kesin olarak yer alıyorsa, $\mathbf{q}_2$ noktası $L$ üzerinde $\mathbf{q}_1$ ile $\mathbf{q}_3$ *arasındadır* deriz. Bir çözümün $L$ ile karşılaştığı iki zaman arasında çözüm $L$ ile karşılaşmıyorsa bu iki zamana *ardışık* deriz.

::: theorem thm:pbt-monotone (Monoton kesişimler)
Bir $\mathbf{x}(t)$ çözümü bir $L$ transversalı ile ardışık $t_1 < t_2 < t_3$ zamanlarında, $\mathbf{q}_i = \mathbf{x}(t_i)$ noktalarında karşılaşsın. O zaman ya $\mathbf{q}_1 = \mathbf{q}_2 = \mathbf{q}_3$ olur ve çözüm periyodiktir, ya da $\mathbf{q}_2$, $L$ üzerinde $\mathbf{q}_1$ ile $\mathbf{q}_3$ arasındadır.
:::

::: proof
$\mathbf{q}_1 = \mathbf{q}_2$ ise çözüm periyodiktir ve $t_2 - t_1$, $T$ periyodunun bir katıdır. $t_1 + T$ zamanı $(t_1, t_2]$ içinde bir kesişimdir, yani $t_2$'dir. Aynı biçimde $t_3 = t_2 + T$ ve $\mathbf{q}_3 = \mathbf{q}_2$ olur.

$\mathbf{q}_1 \ne \mathbf{q}_2$ olsun ve parametreleri $s_1 < s_2$ olsun. $s_1 > s_2$ durumu, $\mathbf{v}$ yerine $-\mathbf{v}$ alınarak aynı biçimde ele alınır. $\mathbf{x}([t_1, t_2])$ yayının çift noktası yoktur. $t_1 \le \sigma < \sigma' \le t_2$ için $\mathbf{x}(\sigma) = \mathbf{x}(\sigma')$ olsaydı, çözüm $T \le t_2 - t_1$ periyoduyla periyodik olurdu ve yukarıdaki gibi $t_2 = t_1 + T$ ve $\mathbf{q}_2 = \mathbf{q}_1$ olurdu. Zamanlar ardışık olduğundan yay, $\bar L$ ile yalnızca uçlarında karşılaşır. Böylece yay ile $L$'nin $[\mathbf{q}_1, \mathbf{q}_2]$ doğru parçası birlikte, @fig:pbt-jordan içindeki gibi basit bir kapalı $C$ eğrisi oluşturur. Jordan eğri teoremine (@thm:jordan-curve) göre $\mathbb{R}^2 \setminus C$ iki açık bağlantılı kümeden oluşur ve $C$ bunların her birinin sınırıdır.

*Doğru parçasının iki tarafı.* $\mathbf{m}$, $(\mathbf{q}_1, \mathbf{q}_2)$ açık doğru parçasının bir noktası olsun ve $B$, $\mathbf{m}$ çevresinde kompakt yayla kesişmeyen bir disk olsun. O zaman $B \setminus C$, $L$'nin her iki yanında birer tane olmak üzere iki açık yarı diskin birleşimidir ve her biri tek bir bileşen içinde yer alır. $\mathbf{m}$ her bileşenin sınırında olduğundan iki bileşen de $B$ ile kesişir. Dolayısıyla iki yarı disk farklı bileşenlerdedir. Doğru parçasının yakın noktaları çevresindeki yarı diskler kısmen örtüşür, bu yüzden artı yarı diski içeren bileşen bütün $\mathbf{m}$ noktaları için aynıdır. Ona $D$, diğer bileşene $E$ deyin.

*Uçlara yakın.* $\mathbf{q}_2$'de @lem:pbt-flow-box akış kutusu $\Psi$'yi, $s_1 < s_2 - \delta$ olacak ve $\mathbf{x}([t_1, t_2 - \delta])$ yayı $U$ ile kesişmeyecek kadar küçük alın. $(s, u)$ koordinatlarında $C$ eğrisi kutuyu, yayın ucu olan $\{ s = s_2, u \le 0 \}$ düşey parçasında ve $\{ u = 0, s \le s_2 \}$ yatay parçasında keser. Kutunun geri kalanı, $\{ s < s_2, u < 0 \}$ açık kadranı ile doğru parçasının artı tarafını içeren bir bağlantılı kümeden oluşur; bu bağlantılı küme $D$ içinde yer alır. Bu küme $\{ s = s_2, u > 0 \}$ kümesini içerir, bu yüzden $t_2$'den biraz büyük $t$ değerleri için $\mathbf{x}(t) \in D$ olur. Aynı biçimde $\mathbf{q}_1$'de $C$ eğrisi küçük bir kutuyu $\{ s = s_1, u \ge 0 \}$ ve $\{ u = 0, s \ge s_1 \}$ kümelerinde keser. $\{ s > s_1, u > 0 \}$ açık kadranı $D$ içindedir ve kutunun geri kalanı, doğru parçasının eksi tarafını içerdiği için $E$ içinde yer alır. Özel olarak $L$'nin parametresi $s_1$'in biraz altında olan noktaları $E$ içindedir ve $t_1$'in biraz altındaki $t$ değerleri için $\mathbf{x}(t)$ de öyledir.

*Çözüm $D$ içinde kalır.* Bir $t > t_2$ için $\mathbf{x}(t) \notin D$ olduğunu varsayın ve $t^*$, $t_2$'den sonra $\mathbf{x}(t^*) \in C$ olan en küçük zaman olsun. Bu zaman vardır, çünkü $t_2$'den biraz büyük $t$ değerleri için $\mathbf{x}(t) \in D$'dir ve $D$ açık olup sınırı $C$'dir. $\mathbf{x}(t^*)$ yay üzerindeyse $\sigma \in [t_1, t_2]$ için $\mathbf{x}(t^*) = \mathbf{x}(\sigma)$ olur ve her $r$ için $\mathbf{x}(t^* - r) = \mathbf{x}(\sigma - r)$ olur. Küçük $r > 0$ için sol taraf $C$ üzerinde değildir, bu yüzden $\sigma - r \notin [t_1, t_2]$ ve $\sigma = t_1$ olur. Böylece her durumda $\mathbf{x}(t^*)$, $[\mathbf{q}_1, \mathbf{q}_2]$ doğru parçası üzerindedir ve $\sigma = t_2$ ile yay üzerinde bulunan $\mathbf{q}_2$ değildir. $t^*$'tan kısa süre önce çözüm $L$'nin eksi tarafındadır. $\mathbf{x}(t^*)$ açık doğru parçası içindeyse, onun yakınında eksi tarafındaki noktalar $E$ içindedir. $\mathbf{x}(t^*) = \mathbf{q}_1$ ise küçük $r > 0$ için $\mathbf{x}(t^* - r) = \mathbf{x}(t_1 - r) \in E$ olur. İkisi de $t_2 < t < t^*$ için $\mathbf{x}(t) \in D$ olmasıyla çelişir. Dolayısıyla her $t > t_2$ için $\mathbf{x}(t) \in D$ olur.

*Üçüncü kesişim.* $\mathbf{q}_3$ noktası $D \cap L$ içindedir. $L \setminus [\mathbf{q}_1, \mathbf{q}_2]$ kümesi, parametreleri $s < s_1$ ve $s > s_2$ olan iki açık aralıktan oluşur. Her biri bağlantılıdır ve $C$ ile kesişmez, bu yüzden tek bir bileşen içinde yer alır. Birincisi $E$'nin noktalarını içerir, dolayısıyla $E$ içindedir. Bu nedenle $s_3 > s_2$ olur.
:::

::: figure fig:pbt-jordan {fig=n4-pbt-jordan width=0.7}
$\mu = 0.3$ için van der Pol sistemi ve pozitif $x$ ekseni üzerindeki $L$ transversalı ile @thm:pbt-monotone teoreminin ispatı. $\mathbf{q}_1$'den $\mathbf{q}_2$'ye giden yay ve $[\mathbf{q}_1, \mathbf{q}_2]$ doğru parçası $C$ kapalı eğrisini oluşturur. $C$'nin içi olan $E$ gölgelidir. Alan doğru parçasını aşağı doğru, $E$'den dış bileşen $D$'ye doğru keser. Bu yüzden $\mathbf{q}_2$'den sonra yörünge $D$ içinde kalır ve bir sonraki kesişim $\mathbf{q}_3$, $\mathbf{q}_2$'nin ötesinde yer alır.
:::

Kesişim zamanlarının sırası ile $L$ üzerindeki sıra şu anlamda örtüşür: periyodik olmayan bir çözümün kesişim noktaları $L$ üzerinde kesin monoton bir dizi oluşturur. Periyodik bir yörünge $L$ ile yalnızca bir noktada karşılaşır, çünkü kesişim noktaları periyotla tekrarlanır ve monotondur.

::: proposition prop:pbt-one-crossing (Limit kümeleri bir transversalla bir kez karşılaşır)
$L$ bir transversal olsun.

1. Periyodik bir yörünge $L$ ile en çok bir noktada karşılaşır.
2. $\boldsymbol{\xi}$ noktasının çözümü $t \ge 0$ için varsa, $\omega(\boldsymbol{\xi})$ kümesi $L$ ile en çok bir noktada karşılaşır.
:::

::: proof
1. Periyodik çözüm $L$ ile karşılaşsın. Kesişim zamanları, $T$ periyodu kadar kaydırmaya göre değişmez bir küme oluşturur. @lem:pbt-flow-box gereğince bu küme ayrık noktalardan oluşur, bu yüzden bir periyot bunlardan sonlu sayıda içerir ve kesişim noktaları $T$ periyoduyla tekrarlanır. @thm:pbt-monotone gereğince kesişim noktaları dizisi ya monotondur ya da sabittir. Tekrarlanan monoton bir dizi sabittir.

2. $\mathbf{y}_1 \ne \mathbf{y}_2$, $\omega(\boldsymbol{\xi}) \cap L$ kümesinin noktaları olsun. @lem:pbt-flow-box gereğince çözüm, $\mathbf{y}_1$ yakınında ve $\mathbf{y}_2$ yakınında, istenildiği kadar geç zamanlarda $L$ ile karşılaşır. Kesişim zamanları yalıtılmıştır, bu yüzden $t_k \to \infty$ olan artan bir $t_1 < t_2 < \cdots$ dizisi oluştururlar. @thm:pbt-monotone gereğince kesişim noktalarının $s_k$ parametreleri monotondur, dolayısıyla $[a, b]$ içinde yakınsar ve her alt dizinin limiti aynıdır. Ama kesişim noktalarının bir alt dizisi $\mathbf{y}_1$'e, bir diğeri $\mathbf{y}_2$'ye yakınsar. Bu bir çelişkidir.
:::

::: check chk:pbt-transversals
1. $\{ (s, 0) : 0 < s < 2 \}$ doğru parçası $x' = y$, $y' = -x + y$ için bir transversal mıdır? $x' = x$, $y' = y$ için?
2. Düzlemin hangi noktalarından geçen bir transversal yoktur?
3. @thm:pbt-monotone teoreminin ispatında çözüm, $t_2$'den sonra yayla neden yeniden karşılaşmaz?
:::

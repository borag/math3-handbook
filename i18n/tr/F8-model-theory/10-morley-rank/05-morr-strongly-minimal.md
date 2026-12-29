---
title: "Güçlü minimal kümeler"
source: content/F8-model-theory/10-morley-rank/05-morr-strongly-minimal.md
source_hash: "40b73930"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

En küçük sonsuz tanımlanabilir kümeler, rankı $1$ ve derecesi $1$ olanlardır. Bu kısım bunların, vektör uzaylarınınkine benzer bir değiştirme özelliği taşıdığını gösterir.

::: definition def:morr-strongly-minimal (Minimal ve güçlü minimal kümeler)
$\mathfrak{M}$ bir yapı ve $\varphi(x, a)$, $a$ parametreleri $M$ içinde olan ve sonsuz bir $D \subseteq M^n$ kümesi tanımlayan bir formül olsun.

1. $D$'nin her tanımlanabilir alt kümesi sonlu ya da $D$ içinde sonlu tümleyenliyse $D$, $\mathfrak{M}$ içinde bir **minimal tanımlanabilir küme**dir (minimal definable set).
2. $\mathfrak{M}$'nin her $\mathfrak{N}$ elemanter genişlemesi için $\varphi(\mathfrak{N}, a)$, $\mathfrak{N}$ içinde minimalse $D$ bir **güçlü minimal küme**dir (strongly minimal set) ve $\varphi(x, a)$ *güçlü minimal bir formül*dür.
3. Sonsuz modelleri olan bir $T$ teorisi, tamsa ve tek değişkenli $x = x$ formülü modellerinde güçlü minimalse *güçlü minimal*dir.
:::

::: proposition prop:morr-sm-tests (Güçlü minimal kümeler için testler)
$\varphi(x, a)$, $\mathfrak{M}$ içinde sonsuz bir küme tanımlasın. Şunlar denktir.

1. $\varphi(x, a)$ güçlü minimaldir.
2. $\operatorname{MR}(\varphi(x, a)) = 1$ ve $\operatorname{MD}(\varphi(x, a)) = 1$.
3. Her $\psi(x, y)$ $\mathcal{L}$-formülü için şu özelliği taşıyan bir $k \in \mathbb{N}$ vardır. $\mathfrak{M}$'nin her $\mathfrak{N}$ elemanter genişlemesi ve $N$ içindeki her $b$ için, $\varphi(x, a) \wedge \psi(x, b)$ ve $\varphi(x, a) \wedge \neg \psi(x, b)$ formüllerinden birinin $\mathfrak{N}$ içinde en çok $k$ çözümü vardır.
4. $\mathfrak{N}$, $\mathfrak{M}$'nin bir elemanter genişlemesi ve $A \subseteq N$, $a$'yı içeren bir küme olsun. O zaman $\varphi(x, a)$'nın $\mathfrak{N}$ içindeki, $A$ üzerinde cebirsel olmayan bütün çözümlerinin $A$ üzerindeki tipi aynıdır.
:::

::: proof
*1, 4'ü verir.* $\psi$, $A$ üzerinde olsun. $\varphi$'nin $\psi$'yi sağlayan çözümleri ya da sağlamayan çözümleri $A$ üzerinde sonlu bir küme oluşturur. Demek ki $A$ üzerinde cebirsel olmayan çözümler aynı yandadır.

*4, 3'ü verir.* $\psi(x, y)$'nin böyle bir $k$'si olmadığını varsayalım. O zaman her $k$ için, bir elemanter genişleme, iki formülün de $k$'den çok çözümünün olduğu bir $b_k$ içerir. Böyle bir elemanın varlığı $a$'nın birinci mertebeden bir özelliğidir. Demek ki @prop:mtyp-realize gereğince bir $\mathfrak{N}$ elemanter genişlemesi, iki formülün de sonsuz sayıda çözümünün olduğu bir $b$ içerir. $A$, $a$ ve $b$'den oluşsun. $\varphi(x, a) \wedge \psi(x, b)$ formülü ve $A$ üzerinde tanımlanabilen sonlu $F$ kümeleri için “$x \notin F$” formülleri bir kısmi tip oluşturur. Demek ki daha ileri bir genişlemede, $A$ üzerinde cebirsel olmayan bir $c$ çözümü ve aynı yolla $\varphi \wedge \neg \psi$'nin böyle bir $c'$ çözümü vardır. Bu, 4 ile çelişir.

*3, 2'yi verir.* $\aleph_0$-doygun bir genişlemede $\varphi(\mathfrak{N}, a)$'nın ayrık iki sonsuz tanımlanabilir alt kümesi yoktur ve sonsuz kümeler, rankı en az $1$ olanlardır.

*2, 1'i verir.* $\mathfrak{N}$, $\mathfrak{M}$'nin bir elemanter genişlemesi, $\mathfrak{N}'$ de $\mathfrak{N}$'nin $\aleph_0$-doygun bir elemanter genişlemesi olsun. $N$ içindeki $b$ için $\varphi(x, a) \wedge \psi(x, b)$ ve $\varphi(x, a) \wedge \neg \psi(x, b)$ formüllerinin ikisinin birden $\mathfrak{N}'$ içindeki rankı $1$ değildir. Demek ki birinin $\mathfrak{N}'$ içinde, dolayısıyla $\mathfrak{N}$ içinde de, sonlu sayıda çözümü vardır.
:::

Test 3 gereğince $\varphi(x, a) \wedge \psi(x, b)$ formülünün, ancak ve ancak $k$'den çok çözümü varsa sonsuz sayıda çözümü vardır. Demek ki “sonsuz sayıda”, $b$ hakkında bir formülle ifade edilir.

::: example ex:morr-sm-examples (Güçlü minimal dört teori)
Her durumda $c, c'$, bir $\mathfrak{N}$ modelinin $A$ üzerinde cebirsel olmayan elemanları olsun.

1. *Sonsuz kümeler.* $c$ ile $c'$'nün transpozisyonu $A$'nın her noktasını sabit bırakan bir otomorfizmadır, çünkü $c, c' \notin A$'dır.
2. *Vektör uzayları.* $V$, bir $K$ cismi üzerinde, $+$, $0$ ve her skaler için bir fonksiyon içeren dilde, sonsuz bir vektör uzayı olsun. $A$'nın $W$ germesinin elemanları terimlerin değerleridir, dolayısıyla $c, c' \notin W$ olur. $W$'nun bir tabanını $c$ ile $V$'nin bir tabanına genişletin; aynısını $c'$ ile de yapın. İki durumda da kalan taban vektörlerinin sayısı $\dim(V/W) - 1$'dir ya da bu sonsuzsa $\dim(V/W)$'dir. Demek ki $V$'nin, $W$'nun her noktasını sabit bırakan ve $c$'yi $c'$'ye götüren doğrusal bir otomorfizması vardır.
3. *Cebirsel kapalı cisimler.* Bu, her modele uygulanan @cor:acfm-line sonucudur.
4. *Ardıl fonksiyonuyla tam sayılar.* $\mathfrak{N} \equiv (\mathbb{Z}, S)$ olsun. O zaman $S$, $N$'nin sonlu döngüsü olmayan birebir örten bir dönüşümüdür, dolayısıyla $N$, $\{S^k(u) : k \in \mathbb{Z}\}$ zincirlerinin bir birleşimidir. $c$, bir $u \in A$'nın zincirinde olsaydı $\{c\}$, $A$ üzerinde tanımlanabilir olurdu. Demek ki $c$'nin ve $c'$'nün zincirleri $A$ ile kesişmez. Bu zincirler farklıysa $S^k(c) \leftrightarrow S^k(c')$ ile yerlerini değiştirin. Eşitse bu zinciri kaydırın. Öbür bütün zincirler sabit kalır.

2\. örnekteki teori tamdır: $K$ üzerindeki, büyüklüğü aynı $\kappa > \lvert K \rvert$ olan sonsuz vektör uzayları izomorftur ve @thm:mstr-vaught uygulanır.
:::

::: example ex:morr-minimal-not-strongly (Minimal, ama güçlü minimal değil)
$\mathfrak{M}$'nin, her $n \geq 1$ için büyüklüğü $n$ olan tam olarak bir sınıfı olan ve başka sınıfı olmayan bir $E$ denklik bağıntısı olsun. $X \subseteq M$'nin sonlu bir $A$ kümesi üzerinde tanımlanabilir olduğunu ve $X$ ile $M \setminus X$'in sonsuz olduğunu varsayalım. Her sınıf sonludur. Demek ki her $m$ için hem $X$ hem de tümleyeni, sınıfının $m$'den çok elemanı olan elemanlar içerir. @prop:mtyp-realize gereğince sayılabilir bir $\mathfrak{N}$ elemanter genişlemesinin sonsuz sınıflarda öyle $c$ ve $c'$ elemanları vardır ki $c$, $X$'in formülünü sağlar, $c'$ sağlamaz.

$\mathfrak{N}$'nin bütün sonsuz sınıflarının büyüklüğü $\aleph_0$'dır ve bunlar $M$ ile kesişmez. Demek ki $\mathfrak{N}$'nin bir otomorfizması $M$'nin her noktasını sabit bırakır ve $c$'yi $c'$'ye götürür; bu bir çelişkidir. O hâlde $M$ minimaldir.

Ama $M$ güçlü minimal değildir. $\mathfrak{N}$ içinde $c$'nin sınıfı sonsuzdur; sonlu sınıfları içerdiğinden tümleyeni de sonsuzdur.
:::

## Değiştirme özelliği

Bir $c \in M^n$ sıralısı, $M^n$'nin $A$ üzerinde tanımlanabilen sonlu bir alt kümesinin içindeyse ya da, aynı anlama gelmek üzere, bileşenlerinin her biri $\operatorname{acl}(A)$ içindeyse *$A$ üzerinde cebirsel*dir. Bu durumda da $c \in \operatorname{acl}(A)$ yazarız.

::: theorem thm:morr-exchange (Değiştirme)
$D$, $\mathfrak{M}$ içinde, $A \subseteq M$ üzerinde tanımlı bir minimal tanımlanabilir küme ve $b, c \in D$ olsun. $c \in \operatorname{acl}(A \cup b)$ ve $c \notin \operatorname{acl}(A)$ ise $b \in \operatorname{acl}(A \cup c)$ olur.
:::

::: proof
$A$ üzerinde öyle bir $\theta(x, y)$ formülü vardır ki $\theta(c, b)$ geçerlidir ve $\theta(x, b)$'nin $D$ içinde tam olarak $n$ çözümü vardır. $\theta(x, y)$'nin $x, y \in D$'yi gerektirdiğini ve her $y$ için $\theta(x, y)$ olan en çok $n$ tane $x$ elemanı olduğunu varsayabiliriz: bu koşulları $\theta$'ya ekleyin.

$b \notin \operatorname{acl}(A \cup c)$ olduğunu varsayalım. $\{y \in D : \theta(c, y)\}$ kümesi $A \cup c$ üzerinde tanımlanabilirdir ve $b$'yi içerir, dolayısıyla sonsuzdur. $D$ minimal olduğundan bu kümenin $D$ içindeki tümleyeni sonludur; diyelim ki $m$ elemanı vardır. $\chi(x)$, $x \in D$ olduğunu ve tam olarak $m$ tane $y \in D$ elemanının $\theta(x, y)$'yi sağlamadığını söylesin. Bu formül $A$ üzerindedir ve $c$ için geçerlidir. $c \notin \operatorname{acl}(A)$ olduğundan sonsuz sayıda çözümü vardır.

$\chi$'nin farklı $c_0, \dots, c_n$ çözümlerini seçin. En çok $(n + 1) m$ tanesi dışında bütün $y \in D$ elemanları $\theta(c_0, y), \dots, \theta(c_n, y)$'nin hepsini sağlar. $D$ kümesi sonsuzdur, dolayısıyla böyle bir $y$ vardır. Ama o zaman $\theta(x, y)$'nin en az $n + 1$ çözümü vardır; bu bir çelişkidir.
:::

@fig:morr-exchange teoremi örneklerin ikisinde gösterir. Bir vektör uzayında $c = \lambda a + \mu b$, $a$ ile $b$'nin germesinde olsun ve $a$'nın germesinde olmasın. O zaman $\mu \neq 0$, dolayısıyla $b = \mu^{-1}(c - \lambda a)$ olur.

::: figure fig:morr-exchange {fig=f8-morr-exchange width=0.95}
Solda: $a$, $b$ ve $c = a + \frac{1}{2} b$ vektörleri. $c$ vektörü $a$'nın doğrusu üzerinde değildir, dolayısıyla $b = 2c - 2a$, $a$ ile $c$'nin germesindedir. Sağda: yapısız bir küme. Burada her $A$ kümesi için $\operatorname{acl}(A) = A$'dır, dolayısıyla $b$ ile birlikte giren bir eleman $b$'dir. Soldaki resim yalnızca gerçek skalerleri gösterir.
:::

Teorem daha büyük kümeler için geçerli değildir. $\mathbb{C}^2$ içinde, $s$ ve $t$ cebirsel bağımsız olmak üzere, $b = (s, t)$ ve $c = (s, 0)$ olsun. O zaman $c \in \operatorname{acl}(b)$ ve $c \notin \operatorname{acl}(\emptyset)$'dir, ama $b \notin \operatorname{acl}(c)$'dir.

::: check chk:morr-strongly-minimal

1. Ayrık iki güçlü minimal kümenin birleşimi güçlü minimal midir? Rankını ve derecesini bulun.
2. $D$ güçlü minimal ve $f \colon D \to D'$, lifleri sonlu olan tanımlanabilir ve örten bir dönüşüm olsun. $D'$'nün güçlü minimal olduğunu gösterin.
3. $(\mathbb{Z}, S)$ içinde $\operatorname{acl}(\{5\})$'i bulun ve $A = \emptyset$, $b = 5$ ve $c = 9$ için değiştirme özelliğini kontrol edin.
:::

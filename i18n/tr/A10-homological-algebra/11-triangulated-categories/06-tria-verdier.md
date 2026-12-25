---
title: "Verdier'nin bölümü"
source: content/A10-homological-algebra/11-triangulated-categories/06-tria-verdier.md
source_hash: "ae498ce4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Alt kategoriler

::: definition def:tria-thick (Üçgenlenmiş ve kalın alt kategoriler)
Üçgenlenmiş bir $\mathcal{T}$ kategorisinin bir *üçgenlenmiş alt kategorisi* $\mathcal{N}$, $0$'ı içeren ve izomorfizmalar ile $[1]$ ve $[-1]$ kaydırmaları altında kapalı olan bir tam alt kategoridir. Seçkin bir üçgenin ilk iki nesnesini içeriyorsa üçüncüsünü de içerir. $X \oplus Y$'yi içerdiği her durumda $X$'i ve $Y$'yi de içeriyorsa ona **kalın alt kategori** (thick subcategory) denir.
:::

::: lean def:tria-thick
:::

O zaman TR2 gereğince, seçkin bir üçgenin herhangi iki nesnesini içeriyorsa üç nesnesini de içerir. Bir $\mathcal{A}$ Abel kategorisi için asiklik kompleksler $\mathsf{K}(\mathcal{A})$'nın kalın bir alt kategorisini oluşturur. Daha genel olarak, @exr:tria-kernel bunu her homolojik funktör için yapar.

$\mathcal{N}$'nin nesnelerini sıfır yapmak istiyoruz. O zaman, üçüncü nesnesi $\mathcal{N}$'de olan morfizmalar, @prop:tria-five gereğince, izomorfizma olmak zorundadır. $S_{\mathcal{N}}$, $N \in \mathcal{N}$ olan bir $X \xrightarrow{s} Y \to N \to X[1]$ seçkin üçgeni bulunan $s\colon X \to Y$ morfizmalarının sınıfı olsun. Asiklik kompleksler için $S_{\mathcal{N}}$, kuazi izomorfizmaların sınıfıdır (@cor:lexh-cone-qis).

::: theorem thm:tria-verdier-quotient (Verdier bölümü) {lean="none: this library has not stated the quotient category and its universal property yet"}
$\mathcal{N}$, $\mathcal{T}$'nin üçgenlenmiş bir alt kategorisi olsun.

1. $S_{\mathcal{N}}$ bir kesirler hesabına izin verir.
2. $\mathcal{T}/\mathcal{N} = \mathcal{T}[S_{\mathcal{N}}^{-1}]$ olsun ve $\mathcal{T}/\mathcal{N}$'nin bir üçgenine, $\mathcal{T}$'nin seçkin bir üçgeninin $Q$ altındaki görüntüsüne izomorf ise seçkin deyin. O zaman $\mathcal{T}/\mathcal{N}$ üçgenlenmiş bir kategoridir ve $Q$ üçgenlenmiş bir funktördür.
3. $N \in \mathcal{N}$ için $Q(N) = 0$'dır. $\mathcal{T}$ üzerinde, bütün $N \in \mathcal{N}$ için $F(N) = 0$ olan her üçgenlenmiş $F$ funktörü, yalnız bir $\bar{F}$ funktörü için $\bar{F}Q$'dur ve $\bar{F}$ üçgenlenmiştir.
:::

$\mathcal{T}/\mathcal{N}$ kategorisine **Verdier bölümü** (Verdier quotient) denir (@fig:tria-quotient).

::: figure fig:tria-quotient {fig=a10-tria-quotient width=0.9}
Üçgenlenmiş bir kategori ve $\mathcal{N}$'ye göre bölüm kategorisi. $\mathcal{N}$'nin nesneleri $0$ olur. Üçüncü nesnesi $\mathcal{N}$'de olan bir $s$ morfizması bir izomorfizma olur, dolayısıyla $X$ ve $X'$ izomorf olur.
:::

::: proof
*Madde 1.* F1: $1_X$'in üçüncü nesnesi $0$'dır. $u$ ve $v$, $S_{\mathcal{N}}$'de ise TR4'te $u$ ve $v$'nin üçüncü nesneleri $\mathcal{N}$'dedir. Dolayısıyla $vu$'nun üçüncü nesnesi de öyledir ve $vu \in S_{\mathcal{N}}$ olur.

F2: $f\colon X \to Y$ olsun ve $N \in \mathcal{N}$ ile $Y' \xrightarrow{s} Y \xrightarrow{e} N \to Y'[1]$ seçkin olsun. TR1 ve TR2 gereğince seçkin bir $X' \xrightarrow{t} X \xrightarrow{ef} N \to X'[1]$ üçgeni vardır. Dolayısıyla $t \in S_{\mathcal{N}}$'dir. TR2 ve TR3 gereğince $f$ ve $1_N$ morfizmaları bu üçgenlerin bir morfizmasına genişler. Onun birinci parçası $f'\colon X' \to Y'$, $sf' = ft$ eşitliğini sağlar.

F3: $s\colon Y \to Y'$, $S_{\mathcal{N}}$'de olsun ve $h = f - g$, $sh = 0$ olsun. $N \in \mathcal{N}$ olan seçkin bir $N \xrightarrow{n} Y \xrightarrow{s} Y' \to N[1]$ üçgeninde, @prop:tria-long-exact gereğince, bir $e\colon X \to N$ için $h = ne$ olur. Seçkin bir $X' \xrightarrow{t} X \xrightarrow{e} N \to X'[1]$ üçgeni alın. O zaman $t \in S_{\mathcal{N}}$ ve $ht = net = 0$ olur.

*Madde 2.* Kaydırma $S_{\mathcal{N}}$'yi kendisine götürür, dolayısıyla, @thm:tria-fractions gereğince toplamsal olan $\mathcal{T}/\mathcal{N}$'ye genişler.

TR1 ve TR2: Bir $Q(f)Q(s)^{-1}$ morfizması $Q(f)$'ye izomorftur ve $f$'nin $\mathcal{T}$'de seçkin bir üçgeni vardır. TR1'in öteki parçaları ve TR2, $\mathcal{T}$'de geçerli oldukları için geçerlidir.

*Bir uzun tam dizi.* $\mathcal{T}$'nin seçkin bir $(u, v, w)$ üçgeninin görüntüsü için $\operatorname{Hom}_{\mathcal{T}/\mathcal{N}}(W, -)$'nin $Y$'de tam olduğunu gösterelim. $Q(b)Q(s)^{-1}\colon W \to Y$'nin $Q(v)$ ile bileşkesi $0$ olsun. O zaman $Q(vb) = 0$'dır, dolayısıyla bir $t \in S_{\mathcal{N}}$ için $vbt = 0$ ve bir $a$ için $bt = ua$ olur. Dolayısıyla $Q(b)Q(s)^{-1} = Q(u)\,Q(a)Q(st)^{-1}$'dir. TR2 geçerli olduğundan @eq:tria-hom-out $\mathcal{T}/\mathcal{N}$'de tamdır. Dolayısıyla @prop:tria-five önermesinin 1. maddesi, aynı ispatla, orada geçerlidir.

TR3: $(u, v, w)$ ve $(u', v', w')$, $\mathcal{T}$'de seçkin olsun; $\alpha\colon X \to X'$ ve $\beta\colon Y \to Y'$ de $\mathcal{T}/\mathcal{N}$'nin $\beta Q(u) = Q(u')\alpha$ olan morfizmaları olsun. $t\colon Y_1 \to Y$ ile $\beta = Q(b)Q(t)^{-1}$ yazın. $u$ ve $t$ için F2 ile ve $\alpha$ ile ortak bir payda için yine F2 ile, $S_{\mathcal{N}}$'de bir $s\colon X_1 \to X$ ve $a\colon X_1 \to X'$ ile $u_1\colon X_1 \to Y_1$ vardır; öyle ki
$$ \alpha = Q(a)Q(s)^{-1}, \qquad tu_1 = us . $$
O zaman $Q(bu_1) = \beta Q(us) = Q(u')\alpha Q(s) = Q(u'a)$ olur. @thm:tria-fractions teoreminin 2. maddesi gereğince $X_1$'in yerine $S_{\mathcal{N}}$'deki bir morfizmanın kaynağını koyabiliriz; öyle ki $bu_1 = u'a$, $\mathcal{T}$'de geçerli olur. $\mathcal{T}$'nin seçkin bir $X_1 \xrightarrow{u_1} Y_1 \to Z_1 \to X_1[1]$ üçgenini alın. $\mathcal{T}$'deki TR3 gereğince $(s, t)$ ve $(a, b)$ çiftleri, üçüncü parçaları $c\colon Z_1 \to Z$ ve $c'\colon Z_1 \to Z'$ olan üçgen morfizmalarına genişler. $Q(s)$ ve $Q(t)$ izomorfizma olduğundan $Q(c)$ de öyledir. $Q(c')Q(c)^{-1}$ morfizması gereken üçüncü parçadır.

TR4: $\alpha\colon X \to Y$ ve $\beta\colon Y \to Z$, $\mathcal{T}/\mathcal{N}$'nin morfizmaları olsun. $t\colon Y_1 \to Y$ ile $\beta = Q(v)Q(t)^{-1}$ ve $s\colon X_1 \to X$ ile $u\colon X_1 \to Y_1$ için $Q(t)^{-1}\alpha = Q(u)Q(s)^{-1}$ yazın. Dolayısıyla $\alpha$, $\beta$ çifti $Q(u)$, $Q(v)$ çiftine izomorftur. TR3 ve @prop:tria-five önermesinin 1. maddesi gereğince verilen üç üçgen, $u$, $v$ ve $vu$'nun üçgenlerinin görüntülerine izomorftur. $\mathcal{T}$'deki bir sekizyüzlünün görüntüsü $f$ ve $g$'yi verir.

*Madde 3.* $N \to 0$ morfizması $S_{\mathcal{N}}$'dedir, dolayısıyla $Q(N) = 0$'dır. $s \in S_{\mathcal{N}}$ ise $F(s)$, @prop:tria-five gereğince bir izomorfizmadır. Dolayısıyla $\bar{F}$, @thm:tria-fractions gereğince vardır ve biriciktir. Üçgenlenmiştir, çünkü $\mathcal{T}/\mathcal{N}$'nin her seçkin üçgeni $\mathcal{T}$'den gelir.
:::

## Ne sıfır olur

::: proposition prop:tria-verdier-kernel (Verdier bölümünün çekirdeği) {lean="none: the proof is long and is left to a later pass"}
$\mathcal{N}$, $\mathcal{T}$'nin üçgenlenmiş bir alt kategorisi olsun. O zaman ancak ve ancak $X$, $\mathcal{N}$'nin bir nesnesinin direkt toplam terimi ise $Q(X) = 0$ olur. $\mathcal{N}$ kalın ise ancak ve ancak $X \in \mathcal{N}$ ise $Q(X) = 0$ olur.
:::

::: proof
$X \oplus Y \in \mathcal{N}$ ise $Q(X) \oplus Q(Y) = 0$'dır, dolayısıyla $Q(X) = 0$ olur. Tersine, $Q(1_X) = 0$ olsun. @thm:tria-fractions gereğince $S_{\mathcal{N}}$'deki bir $t\colon X' \to X$, $0$'dır. $0\colon X' \to X$'in üçgeninin üçüncü nesnesi $X \oplus X'[1]$'dir (@exr:tria-sum). Dolayısıyla $X \oplus X'[1] \in \mathcal{N}$ olur.
:::

::: example ex:tria-rational (Sonlu kohomoloji sıfır olur)
$\mathcal{T}$, @ex:tria-k0 örneğindeki kategori olsun, $\mathcal{N}$ de kohomoloji grupları sonlu olan komplekslerden oluşsun. $\mathcal{N}$ kalındır. $\mathbb{Z} = \operatorname{Hom}(\mathbb{Z}, \mathbb{Z})$'deki her $n \neq 0$, $S_{\mathcal{N}}$'dedir, çünkü $P_n$ konisinin kohomolojisi $\mathbb{Z}/n$'dir. $\operatorname{Hom}_{\mathcal{T}/\mathcal{N}}(\mathbb{Z}, \mathbb{Z}) = \mathbb{Q}$ olduğunu ileri sürüyoruz.

$\mathbb{Z} \xleftarrow{s} A \xrightarrow{f} \mathbb{Z}$ bir çatı olsun. O zaman $H^0(s)$'nin koçekirdeği sonludur, dolayısıyla $H^0(A) = \operatorname{Hom}(\mathbb{Z}, A)$'daki bir sınıf bir $n \neq 0$ tam sayısına gider. Çatıyı bu $\mathbb{Z} \to A$ boyunca kısıtlarız ve tam sayılardan oluşan $(n, m)$ çatısını elde ederiz. Böyle iki $(n, m)$ ve $(n', m')$ çatısı ancak ve ancak $m/n = m'/n'$ ise denktir.
:::

::: example ex:tria-roof (Bir morfizma olmayan bir çatı)
$\mathcal{N}$, $\mathsf{K}(\mathsf{Ab})$'deki asiklik kompleksler olsun. @ex:tria-opening içindeki $P$ kompleksinin bir $s\colon P \to \mathbb{Z}/2$ kuazi izomorfizması ve $\pi\colon P \to \mathbb{Z}[1]$ morfizması vardır. Dolayısıyla şu çatı vardır:
$$ \mathbb{Z}/2 \xleftarrow{\ s\ } P \xrightarrow{\ \pi\ } \mathbb{Z}[1] . $$ {#eq:tria-roof-z2}
Bu, hiçbir $f$ için $Q(f)$ değildir. $\mathsf{K}(\mathsf{Ab})$'deki biricik $\mathbb{Z}/2 \to \mathbb{Z}[1]$ morfizması $0$'dır, çünkü iki kompleksin ortak bir derecesi yoktur. Çatı $0$ ise $Q(\pi) = 0$'dır ve bir $t\colon A \to P$ kuazi izomorfizması için $\pi t = 0$ olur. $P$, projektif grupların sınırlı bir kompleksi olduğundan @cor:resl-complex-projective, $tr = 1$ olan bir $r\colon P \to A$ verir. O zaman $\pi = \pi t r = 0$ olur, ama @ex:tria-opening gereğince $\pi \neq 0$'dır.
:::

@eq:tria-roof-z2 çatısı yenidir ve $0 \to \mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/2 \to 0$ genişlemesinin başka bir biçimidir. Bölüm 12, $\mathsf{K}(\mathcal{A})$'nın asiklik komplekslere göre bölüm kategorisini, yani türetilmiş kategoriyi inceler.

::: check chk:tria-verdier
1. $\mathcal{N} = 0$ ve $\mathcal{N} = \mathcal{T}$ için $\mathcal{T}/\mathcal{N}$ nedir?
2. $N \in \mathcal{N}$ olsun. Neden $Q(X) \cong Q(X \oplus N)$'dir?
3. @ex:tria-rational içinde $\mathbb{Z}$'nin ve $P_6$'nın $\mathcal{T}/\mathcal{N}$'deki görüntüleri nedir?
:::

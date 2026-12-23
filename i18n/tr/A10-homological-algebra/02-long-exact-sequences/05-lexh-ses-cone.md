---
title: "Bir kısa tam dizi bir konidir"
source: content/A10-homological-algebra/02-long-exact-sequences/05-lexh-ses-cone.md
source_hash: "76ffcf68"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Karşılaştırma

$0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$ komplekslerin bir kısa tam dizisi olsun. O zaman $C$, $f$'nin koçekirdeğidir. $f$'nin konisiyle şu morfizma aracılığıyla ilişkilidir:
$$ \varphi\colon \operatorname{cone}(f) \to C, \qquad \varphi(a, b) = gb . $$ {#eq:lexh-phi}
$g(fa + db) = dgb$ olduğundan diferansiyellerle değişmelidir.

::: proposition prop:lexh-ses-cone (Koni ve bölüm kompleksi) {lean="none: the proof is long and is left to a later pass"}
Bir Abel kategorisinde komplekslerin bir kısa tam dizisi için $\varphi\colon \operatorname{cone}(f) \to C$ bir kuazi izomorfizmadır.
:::

::: proof
$g$ epi olduğundan $\varphi$ epidir. Çekirdeği, $gb = 0$ olan, yani biricik bir $a'\colon X \to A^i$ için $b = fa'$ olan $(a, b)$'lerden oluşur. Demek ki $(a, a') \mapsto (a, fa')$, $\operatorname{cone}(1_A)$'dan $\ker \varphi$'ye bir izomorfizmadır ve $d(a, fa') = (-da,\ f(a + da'))$ olduğundan diferansiyellerle değişmelidir. @ex:lexh-cones gereğince $\operatorname{cone}(1_A)$ büzülebilirdir, dolayısıyla $\ker \varphi$ asikliktir. $0 \to \ker\varphi \to \operatorname{cone}(f) \to C \to 0$ dizisinin uzun tam dizisi, $\varphi$'nin bir kuazi izomorfizma olduğunu gösterir.
:::

$n\colon C \to C$ için bu, @ex:lexh-cones örneğindeki, $\operatorname{cone}(n)$'nin kohomolojisinin $C/nC$'ninki olduğu iddiasıdır.

## Bir işaret

Şimdi $H^i(C)$'den $H^{i+1}(A)$'ya iki morfizma vardır: $\delta$ bağlantı morfizması ve koni üzerinden giden $H^i(\pi) H^i(\varphi)^{-1}$. Bunlar eşit değildir.

::: proposition prop:lexh-triangle-sign (Üçgenin işareti) {lean="none: the proof is long and is left to a later pass"}
Bir Abel kategorisinde komplekslerin bir kısa tam dizisi için şu geçerlidir:
$$ \delta \circ H^i(\varphi) = -H^i(\pi) . $$ {#eq:lexh-sign}
Demek ki $H^i(C) \cong H^i(\operatorname{cone}(f)) \to H^{i+1}(A)$ bileşkesi $-\delta$'dır.
:::

::: proof
$(a, b)\colon X \to \operatorname{cone}(f)^i$ bir koçevrim olsun. O zaman $da = 0$ ve $fa + db = 0$'dır. $C$'nin $\varphi(a, b) = gb$ koçevriminin kaldırması $b$'dir ve $db = f(-a)$'dır. @prop:lexh-delta-formula gereğince $\delta[gb] = -[a] = -H^i(\pi)[(a, b)]$ olur. Bir örtüden sonra $H^i(\operatorname{cone}(f))$'ye giden her morfizma bir koçevrimin sınıfıdır.
:::

::: example ex:lexh-sign (Üç elemanlı cisim üzerinde işaret)
$A = \mathbb{F}_3[-1]$ olsun, $B$, $0$ ve $1$ derecelerinde $\mathbb{F}_3 \xrightarrow{1} \mathbb{F}_3$ olsun ve $0$ derecesinde $C = \mathbb{F}_3$ olsun. $1$ derecesindeki $f$ içermesi ve $0$ derecesindeki $g$ bölüm dönüşümü bir kısa tam dizi oluşturur. $c = 1$ olsun. Kaldırması $b = 1$'dir ve $db = 1$'dir, dolayısıyla $\delta[1] = [1]$ olur. $\operatorname{cone}(f)$'nin $0$ derecesindeki bir koçevrimi, $a + b = 0$ olan bir $(a, b)$ ikilisidir. $c = 1$'e giden koçevrim $(-1, 1)$'dir ve $\pi(-1, 1) = -1$'dir. $\mathbb{F}_3$'te $-1 \neq 1$'dir.
:::

Bu kitap $\pi$'yi korur ve işareti karşılaştırmaya koyar. @exr:lexh-negative öteki seçimi, $-\pi$'yi inceler.

## Her derecede parçalanan diziler

$\varphi$ ne zaman bir homotopi denkliğidir? @ex:chcx-no-inverse örneğinde değildir: $0$ derecesindeki $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$ dizisi için $\varphi$ morfizması $P \to \mathbb{Z}/2$ kuazi izomorfizmasıdır ve $\mathsf{K}(\mathsf{Ab})$'de tersi yoktur.

::: definition def:lexh-split (Derece derece parçalanan dizi) {lean="none: the definition is left to a later pass, with the results that use it"}
Bir toplamsal kategoride bir **derece derece parçalanan dizi** (degreewise split sequence), komplekslerin $A \xrightarrow{f} B \xrightarrow{g} C$ morfizmalarından ve her $i$ için $s^i\colon C^i \to B^i$ ve $r^i\colon B^i \to A^i$ morfizmalarından oluşur; bunlar şunları sağlar:
$$ rf = 1, \qquad gs = 1, \qquad gf = 0, \qquad rs = 0, \qquad fr + sg = 1 . $$ {#eq:lexh-split}
:::

Demek ki her $B^i$, $A^i \oplus C^i$ biçarpımıdır, ama $s$ ve $r$'nin diferansiyellerle değişmeli olması gerekmez. Bir Abel kategorisinde komplekslerin bir kısa tam dizisi, her $g^i$'nin bir $s^i$ kesiti olduğunda bu türdendir. O zaman $r^i$, $fr = 1 - sg$ ile belirlenir. $C^i$'ler projektif olduğunda ya da $A^i$'ler injektif olduğunda durum her zaman budur. Bir koninin @eq:lexh-cone-ses dizisi, $s(a) = (a, 0)$ ve $r(a, b) = b$ ile, her derecede parçalanır.

::: theorem thm:lexh-split-cone (Derece derece parçalanan diziler ve koniler) {lean="none: the proof is long and is left to a later pass"}
$A \xrightarrow{f} B \xrightarrow{g} C$, $s$ ve $r$ ile, bir toplamsal kategoride bir derece derece parçalanan dizi olsun. Şunu alın:
$$ \theta = r\,d\,s\colon C^i \to A^{i+1} . $$ {#eq:lexh-theta}

1. $\theta\colon C \to A[1]$ komplekslerin bir morfizmasıdır. Bir Abel kategorisinde $H^i(\theta) = \delta$'dır.
2. $\varphi\colon \operatorname{cone}(f) \to C$ bir homotopi denkliğidir. Bir tersi $\psi(c) = (-\theta c,\ sc)$'dir ve $\varphi\psi = 1$'dir.
3. $\varphi\iota = g$ ve $\pi\psi = -\theta$'dır.
:::

::: proof
Önce $d$'yi $s$ ve $r$ ile karşılaştırıyoruz. $g(ds - sd) = dgs - d = 0$'dır. Demek ki $rs = 0$ olduğundan $ds - sd = (fr + sg)(ds - sd) = fr(ds - sd) = frds$'dir. Yani şu geçerlidir:
$$ ds = sd + f\theta . $$ {#eq:lexh-ds}
Aynı biçimde $(rd - dr)f = 0$'dır, dolayısıyla $rd - dr = (rd - dr)sg = rdsg$ olur, yani şu geçerlidir:
$$ rd = dr + \theta g . $$ {#eq:lexh-rd}

*Madde 1.* @eq:lexh-ds eşitliğine $d$'yi uygulayın. O zaman $0 = d^2s = dsd + f d\theta = (sd + f\theta)d + fd\theta = f(\theta d + d\theta)$ olur. $rf = 1$ olduğundan $\theta d = -d\theta$'dır ve $-d$, $A[1]$'in diferansiyelidir. $c$ bir koçevrim ise $sc$, $c$'nin bir kaldırmasıdır ve $dsc = f\theta c$'dir. Demek ki @prop:lexh-delta-formula gereğince $\delta[c] = [\theta c]$ olur.

*Madde 2.* $\psi$ morfizması diferansiyellerle değişmelidir:
$$ d\psi(c) = \bigl(d\theta c,\ -f\theta c + dsc\bigr) = \bigl(-\theta dc,\ sdc\bigr) = \psi(dc) . $$
Ayrıca $\varphi\psi = gs = 1$'dir. Öteki bileşke için $h(a, b) = (rb, 0)$ alın. O zaman
$$ \begin{aligned} (dh + hd)(a, b) &= (-drb,\ frb) + \bigl(r(fa + db),\ 0\bigr) \\ &= (a + \theta gb,\ frb) = (a, b) - (-\theta gb,\ sgb) = (1 - \psi\varphi)(a, b) , \end{aligned} $$
olur; burada @eq:lexh-rd eşitliğini ve $frb = b - sgb$'yi kullandık.

*Madde 3.* İki eşitlik de tanımlardan çıkar.
:::

Demek ki $\mathsf{K}(\mathcal{A})$'da $A \to B \to C$ dizisi, $-\theta\colon C \to A[1]$ ile birlikte, $A \to B \to \operatorname{cone}(f) \to A[1]$ dizisine izomorftur. İşaret @prop:lexh-triangle-sign önermesindekidir. @exr:lexh-not-split, dizinin komplekslerin bir dizisi olarak parçalanıp parçalanmadığını $\theta$'nın nasıl belirlediğini gösterir.

## Silindir

Hedefinin yerine ona homotopi denk bir kompleks koyarsak, her morfizma bir derece derece parçalanan dizinin birinci morfizması olur.

::: definition def:lexh-cylinder (Bir morfizmanın silindiri) {lean="none: Mathlib has no the mapping cylinder of a morphism of complexes"}
$f\colon A \to B$ bir toplamsal kategoride komplekslerin bir morfizması olsun. $f$'ye ait **kompleks morfizmasının silindiri** (cylinder of a morphism), şu $\operatorname{cyl}(f)$ kompleksidir:
$$ \operatorname{cyl}(f)^i = A^i \oplus A^{i+1} \oplus B^i, \qquad d(a, a', b) = (da - a',\ -da',\ fa' + db) . $$ {#eq:lexh-cylinder}
:::

::: proposition prop:lexh-cylinder (Silindir ve koni) {lean="none: the statement uses the mapping cylinder of a morphism of complexes, which Mathlib does not have"}
$k(a) = (a, 0, 0)$, $j(b) = (0, 0, b)$ ve $q(a, a', b) = fa + b$ alın. O zaman $\operatorname{cyl}(f)$'de $d^2 = 0$'dır ve $k$, $j$ ve $q$, $qk = f$ ve $qj = 1$ olan, komplekslerin morfizmalarıdır. $q\colon \operatorname{cyl}(f) \to B$ morfizması, tersi $j$ olan bir homotopi denkliğidir. Şu derece derece parçalanan dizi vardır:
$$ A \xrightarrow{\ k\ } \operatorname{cyl}(f) \xrightarrow{\ (a, a', b) \mapsto (a', b)\ } \operatorname{cone}(f) . $$ {#eq:lexh-cylinder-sequence}
:::

::: proof
$d^2(a, a', b)$'nin birinci bileşeni $d(da - a') + da' = 0$'dır ve öteki ikisi koninin bileşenleridir. Ayrıca $qd(a, a', b) = fda - fa' + fa' + db = dq(a, a', b)$'dir ve $k$ ile $j$ hakkındaki iddialar doğrudan görülür. $h(a, a', b) = (0, -a, 0)$ alın. O zaman
$$ (dh + hd)(a, a', b) = (a,\ da,\ -fa) + (0,\ -da + a',\ 0) = (a,\ a',\ -fa) = (1 - jq)(a, a', b) . $$
olur. Dizi $s(a', b) = (0, a', b)$ ve $r(a, a', b) = a$ ile parçalanır.
:::

@fig:lexh-cylinder üç kompleksi çizer. @eq:lexh-cylinder-sequence dizisi için $\theta(a', b) = rds(a', b) = -a'$'dür. Demek ki yukarıdaki işaretle uyumlu olarak $-\theta = \pi$'dir. Topolojide bir $X \to Y$ dönüşümünün silindiri, $X \times [0, 1]$'i bir ucu boyunca $Y$'ye yapıştırır; koni ise öteki ucu bir noktaya büzer.

::: figure fig:lexh-cylinder {fig=a10-lexh-cylinder width=0.95}
Bir $A$ doğru parçasından bir $B$ doğru parçasına giden bir morfizma için, $f$'nin silindiri ve bölüm kompleksleri. Solda: silindir üstte $A$'yı, altta $B$'yi içerir. Sağda: $A$'ya göre bölüm kompleksi konidir.
:::

::: check chk:lexh-ses-cone
1. $\mathcal{A}$ bir Abel kategorisi olmak üzere, $f\colon A \to B$, $\mathsf{Ch}(\mathcal{A})$'da mono ve bir kuazi izomorfizma olsun. $B/f(A)$'nın kohomolojisi nedir?
2. @thm:lexh-split-cone teoreminde $s$ diferansiyellerle değişmeli olsun. $\theta$ ve $\delta$ nedir?
3. $f\colon 0 \to B$ için ve $f\colon A \to 0$ için $\operatorname{cyl}(f)$'yi betimleyin.
:::

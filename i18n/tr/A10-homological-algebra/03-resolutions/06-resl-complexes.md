---
title: "Bir kompleksin çözülümünü kurmak"
source: content/A10-homological-algebra/03-resolutions/06-resl-complexes.md
source_hash: "21570784"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bütün bir kompleks birden

Bir $\eta\colon M \to I$ injektif çözülümü, tek terimli bir kompleksten çıkan bir kuazi izomorfizmadır. Şimdi aynısını çok terimli bir $C$ kompleksi için yapıyoruz. Her $C^i$'yi injektif bir nesnenin içine gömersek yeni terimler yeni kohomoloji getirir. Bu yüzden ispat her seferinde bir terim ekler ve doğru terimi bir ileri itme oluşturur (@fig:resl-complex).

::: lemma lem:resl-pushout (Bir mononun ileri itmesi) {lean="none: the proof is long and is left to a later pass"}
Bir Abel kategorisinde $v\colon Y \to X$ mono ve $e\colon Y \to C$ bir morfizma olsun. $S$, $j_X\colon X \to S$ ve $j_C\colon C \to S$ morfizmalarıyla, $(v, -e)\colon Y \to X \oplus C$'nin koçekirdeği olsun. O zaman şunlar geçerlidir:

1. $j_Xv = j_Ce$'dir ve $j_C$ monodur;
2. $v$ bir $\ker e \to \ker j_X$ izomorfizması indükler;
3. $j_C$ bir $C/\operatorname{im} e \to S/\operatorname{im} j_X$ izomorfizması indükler.
:::

::: proof
Madde 1'deki eşitlik $S$'nin tanımıdır. Örtülerle takip yapıyoruz (@prop:chcx-covers). $(x, c)$, $j_Xx + j_Cc = 0$ olan bir ikili olsun. $Y \to X \oplus C \to S$, $X \oplus C$'de tam olduğundan, bir örtüden sonra bir $y$ için $(vy, -ey)$'dir. $x = 0$ ise $v$ mono olduğundan $y = 0$'dır ve $c = 0$'dır. Demek ki $j_C$ monodur. $c = 0$ ise $ey = 0$ ve $x = vy$'dir. Demek ki $\ker e \to \ker j_X$ epidir ve $v$ mono olduğundan monodur. Madde 3 için: $S/\operatorname{im} j_X$ ve $C/\operatorname{im} e$'nin ikisi de, $X \oplus C$'nin $X$'e ve $(v, -e)$'nin görüntüsüne göre bölüm nesnesidir.
:::

::: theorem thm:resl-complex-injective (Bir kompleksin injektif çözülümü) {lean="none: the proof is long and is left to a later pass"}
$\mathcal{A}$ yeterince injektif nesnesi olan bir Abel kategorisi ve $C$, bütün $i < m$ için $C^i = 0$ olan bir kompleks olsun. $i < m$ için $I^i = 0$ olan, injektif nesnelerin bir $I$ kompleksi ve her derecede mono olan bir $u\colon C \to I$ kuazi izomorfizması vardır.
:::

::: figure fig:resl-complex {fig=a10-resl-complex width=0.95}
İspatın merdiveni. Renkli adım $I^{n+1}$'i, $I^n/B^n(I)$ ile $C^{n+1}$'in $C^n/B^n(C)$ üzerindeki $S$ ileri itmesinden kurar. $I$'nin diferansiyeli ve yeni düşey ok, ikisi de $S$ üzerinden geçer.
:::

::: proof
Tümevarım kullanıyoruz. Bütün $i \leq n$ için $I^i$, $u^i$ ve $d^{i-1}\colon I^{i-1} \to I^i$'nin elimizde olduğunu varsayın; öyle ki $u$, $d$ ile değişmeli olsun, her $u^i$ mono olsun ve şunlar geçerli olsun:

- \(a) $i < n$ için $H^i(u)$ bir izomorfizmadır;
- \(b) $u^n$ bir $v\colon C^n/B^n(C) \to I^n/B^n(I)$ monosu indükler.

$n = m - 1$ için bütün nesneler $0$'dır. Sonraki adım için $Y = C^n/B^n(C)$ ve $X = I^n/B^n(I)$ alın. $e\colon Y \to C^{n+1}$, $d$ tarafından indüklensin. O zaman $\ker e = H^n(C)$ ve $\operatorname{im} e = B^{n+1}(C)$'dir. $S$, @lem:resl-pushout lemmasındaki gibi olsun ve injektif bir nesneye giden bir $S \to I^{n+1}$ monosu seçin. $d^n$ ve $u^{n+1}$'i şu bileşkeler olarak tanımlayın:
$$ I^n \to X \xrightarrow{j_X} S \to I^{n+1}, \qquad C^{n+1} \xrightarrow{j_C} S \to I^{n+1} . $$
O zaman $d^nd^{n-1} = 0$'dır ve $u^{n+1}$ monodur. $j_Xv = j_Ce$'den $d^nu^n = u^{n+1}d$ elde ederiz. $X \to I^{n+1}$'in çekirdeği $H^n(I)$'dir ve bu $\ker j_X$'tir. Demek ki lemmanın 2. maddesi $H^n(u)$'nun bir izomorfizma olduğunu söyler ve $n + 1$ için (a) geçerlidir. $d^n$'nin görüntüsü $\operatorname{im} j_X$'tir, dolayısıyla madde 3, $C^{n+1}/B^{n+1}(C) \cong S/\operatorname{im} j_X \subseteq I^{n+1}/B^{n+1}(I)$ verir ve bu, $n + 1$ için (b)'dir.
:::

## İnjektif nesnelerin kompleksleri

İnjektif nesnelerin alttan sınırlı kompleksleri arasında bir kuazi izomorfizma bir homotopi denkliğidir. Nedeni, karşılaştırma teoreminin ikinci bir biçimidir.

::: lemma lem:resl-acyclic-maps (Asiklik bir kompleksten çıkan morfizmalar) {lean="none: the proof is long and is left to a later pass"}
$A$ asiklik bir kompleks ve $I$, injektif nesnelerin alttan sınırlı bir kompleksi olsun. O zaman her $f\colon A \to I$ morfizması $0$'a homotoptur.
:::

::: proof
Bütün $i$'ler için $f^i = ds^i + s^{i+1}d$ olan $s^i\colon A^i \to I^{i-1}$'leri kuruyoruz. Küçük $i$ için $I^i = 0$ ve $I^{i-1} = 0$'dır ve $s^i = 0$ alırız. $i \leq n$ için $s^i$'nin, $i < n$ için eşitlikle birlikte, verildiğini varsayın. $g = f^n - ds^n\colon A^n \to I^n$ olsun. O zaman $gd = df^{n-1} - ds^nd = df^{n-1} - d(f^{n-1} - ds^{n-1}) = 0$'dır. Demek ki $g$, $d$ aracılığıyla $A^{n+1}$'in bir alt nesnesi olan $A^n/B^n(A) = A^n/Z^n(A)$ üzerinde tanımlıdır. $I^n$ injektif olduğundan $g$, $s^{n+1}d = g$ olan bir $s^{n+1}\colon A^{n+1} \to I^n$'ye genişler.
:::

::: theorem thm:resl-injective-qis (İnjektif komplekslerin kuazi izomorfizmaları) {lean="none: the proof is long and is left to a later pass"}
$I$ ve $J$, injektif nesnelerin alttan sınırlı kompleksleri olsun. O zaman her $f\colon I \to J$ kuazi izomorfizması bir homotopi denkliğidir.
:::

::: proof
$f$'nin $E$ konisinin terimleri $I^{i+1} \oplus J^i$'dir. Bunlar injektiftir ve $E$ alttan sınırlıdır. @cor:lexh-cone-qis gereğince $E$ asikliktir, dolayısıyla @lem:resl-acyclic-maps gereğince birim morfizması $0$'a homotoptur. Buradan $E$ büzülebilirdir ve $f$ bir homotopi denkliğidir (@thm:lexh-cone-contractible).
:::

::: proposition prop:resl-qis-hom (İnjektif nesnelerin bir kompleksine giden morfizmalar) {lean="none: the proof is long and is left to a later pass"}
$s\colon A \to B$ komplekslerin bir kuazi izomorfizması ve $I$, injektif nesnelerin alttan sınırlı bir kompleksi olsun. O zaman $g \mapsto gs$ olan $\operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(B, I) \to \operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(A, I)$ dönüşümü birebir ve örtendir.
:::

::: proof
$s$'nin $E$ konisi için homotopi sınıflarının uzun tam dizisinde (@cor:lexh-hom-sequence) verilen dönüşüm $\operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(E, I)$ ile $\operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(E, I[1])$ arasındadır. $E$ konisi asikliktir (@cor:lexh-cone-qis), dolayısıyla @lem:resl-acyclic-maps gereğince iki grup da $0$'dır.
:::

Şimdi $u\colon C \to I$ ve $u'\colon C \to I'$, injektif nesnelerin alttan sınırlı komplekslerine giden iki kuazi izomorfizma olsun. Önerme, $\mathsf{K}(\mathcal{A})$'da $gu = u'$ olan tek bir $g\colon I \to I'$ sınıfı verir ve bu $\mathsf{K}(\mathcal{A})$'da bir izomorfizmadır. Bir $C \to C'$ morfizması aynı biçimde tek bir $I \to I'$ sınıfı verir. Bölüm 12 türetilmiş kategoriyi bu iki olgudan kurar.

::: example ex:resl-two-term (İki terimli bir kompleks)
$C$, $0$ ve $1$ derecelerinde $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$ olsun. İspatı izliyoruz.

1. $0$ derecesinde, $u^0$ içerme olmak üzere, $I^0 = \mathbb{Q}$ alın.
2. İleri itme $S = (\mathbb{Q} \oplus \mathbb{Z})/\langle (1, -2) \rangle$'dir. $(x, c) \mapsto (2x + c,\ c + 2\mathbb{Z})$ dönüşümü $S$'den $\mathbb{Q} \oplus \mathbb{Z}/2$'ye bir izomorfizmadır. Onu $I^1 = \mathbb{Q} \oplus \mathbb{Q}/\mathbb{Z}$'nin içine gömeriz ve $d^0(x) = (2x, 0)$ ve $u^1(c) = (c, \tfrac{c}{2})$ elde ederiz.
3. Şimdi $X = I^1/\operatorname{im} d^0 = \mathbb{Q}/\mathbb{Z}$ ve $C^2 = 0$'dır. Demek ki $S$, $\mathbb{Q}/\mathbb{Z}$'nin $\{0, \tfrac12\}$'ye göre bölüm grubudur. Bu, $j_X = 2$ ile, yine $\mathbb{Q}/\mathbb{Z}$'dir. Demek ki $I^2 = \mathbb{Q}/\mathbb{Z}$ ve $d^1(q, r) = 2r$'dir ve $d^1$ örtendir.

Sonuç $\mathbb{Q} \to \mathbb{Q} \oplus \mathbb{Q}/\mathbb{Z} \to \mathbb{Q}/\mathbb{Z}$'dir. $C$ için olduğu gibi, kohomolojisi yalnızca $1$ derecesindeki $\{r : 2r = 0\} \cong \mathbb{Z}/2$'dir. Birinci dönüşüm, büzülebilir bir $\mathbb{Q} \to \mathbb{Q}$ kompleksini ayırır. Geriye, $\mathbb{Z}/2$'nin $1$ derecesine taşınmış $\mathbb{Q}/\mathbb{Z} \xrightarrow{2} \mathbb{Q}/\mathbb{Z}$ injektif çözülümü kalır.
:::

## Dual önermeler

$\mathcal{A}^{\mathrm{op}}$'ta bu kısmın önermeleri şunu söyler.

::: corollary cor:resl-complex-projective (Bir kompleksin projektif çözülümü) {lean="none: the proof is long and is left to a later pass"}
$\mathcal{A}$ bir Abel kategorisi olsun.

1. $\mathcal{A}$'da yeterince projektif nesne varsa ve bütün $i > m$ için $C^i = 0$ ise $i > m$ için $P^i = 0$ olan, projektif nesnelerin bir $P$ kompleksi ve her derecede epi olan bir $P \to C$ kuazi izomorfizması vardır.
2. $P$, projektif nesnelerin üstten sınırlı bir kompleksi olsun. $P$'den asiklik bir komplekse giden her morfizma $0$'a homotoptur. Her $s\colon A \to B$ kuazi izomorfizması için $\operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(P, A) \to \operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(P, B)$ dönüşümü birebir ve örtendir.
3. Projektif nesnelerin üstten sınırlı kompleksleri arasındaki bir kuazi izomorfizma bir homotopi denkliğidir.
:::

Sınırlar gereklidir. @prop:chcx-not-contractible önermesindeki asiklik kompleksin her derecedeki terimi $\mathbb{Z}/4$ ve bütün dönüşümleri $2$'dir. $\mathbb{Z}/4$ üzerinde bu modül projektif ve injektiftir (@exr:resl-zn-injective). $0$'a giden morfizma bir kuazi izomorfizmadır, ama bir homotopi denkliği değildir, çünkü kompleks büzülebilir değildir.

::: check chk:resl-complexes
1. $C$ asiklik ve alttan sınırlı olsun. @thm:resl-complex-injective teoremindeki $I$ kompleksi hakkında ne söyleyebilirsiniz?
2. @lem:resl-acyclic-maps lemmasının ispatı $I$'nin alttan sınırlı olduğunu nerede kullanır?
3. İnjektif çözülümler için @cor:resl-unique sonucunu @prop:resl-qis-hom önermesinden çıkarın.
:::

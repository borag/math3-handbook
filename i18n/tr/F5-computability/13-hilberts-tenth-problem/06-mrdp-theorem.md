---
title: MRDP teoremi
source: content/F5-computability/13-hilberts-tenth-problem/06-mrdp-theorem.md
source_hash: "0296ed13"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bütün parçalar yerinde. Aşağıdaki ilk ispat Bölüm 9'daki formülleri, ikinci ispat Bölüm 1'deki makineleri izler.

## $\Sigma_1$ formüllerinden ispat

::: proof (@thm:mrdp-mrdp ispatı)
$A \subseteq \mathbb{N}^k$ h.s. olsun. @thm:ginc-ce-sigma-one gereğince $A$, $\varphi$ sınırlı olmak üzere (@def:pa-delta-zero) $\exists y_1 \cdots \exists y_n \, \varphi$ formülüyle tanımlanır. @prop:mrdp-closure varlıksal niceleyicilere izin verdiği için, her sınırlı formülün bir Diofant bağıntısı tanımladığını göstermek yeterlidir.

Her değillemeyi $\neg \forall z < t \, \psi \equiv \exists z < t \, \neg \psi$ eşdeğerliği, bunun duali ve De Morgan kuralları ile içeri itin. Sonuç, $\neg$ işaretinin yalnızca atomik formüllerin önünde durduğu sınırlı bir formüldür. Bu tür formüllerin her birinin serbest değişkenlerinin bir Diofant bağıntısını tanımladığını tümevarımla ispatlayacağız. $\mathcal{L}_A$ dilindeki (@def:pa-language) bir terim, katsayıları $\mathbb{N}$ içinde olan bir polinomu gösterir.

Atomik ve değillenmiş atomik formüller. $s = t$ Diofant'tır. $s < t$ de öyledir, çünkü $\exists w \, (s + w + 1 = t)$ biçimindedir. Sonra $s \ne t$ formülü $s < t \vee t < s$, $\neg (s < t)$ formülü ise $t < s \vee s = t$ olur.

$\wedge$, $\vee$ ve $\exists z < t$. İlk ikisi için @prop:mrdp-closure geçerlidir. $\exists z < t \, \psi$ ise $\exists z \, (z < t \wedge \psi)$ biçimindedir.

$\forall z < t \, \psi$. $\psi$, $R(z, b)$ Diofant bağıntısını tanımlasın; burada $b$ diğer serbest değişkenleri listeler. O zaman $\forall z < t \, \psi$ ancak ve ancak $t = 0$ ise ya da $y + 1 = t$ olan bir $y$ için $\forall z \le y \, R(z, b)$ ise sağlanır. Son bağıntı @cor:mrdp-bounded gereğince Diofant'tır ve $t$ polinomunu yerine koymak bunu bozmaz.
:::

@thm:mrdp-ce ile birlikte, h.s. kümeler tam olarak Diofant kümeleridir. Bu teorem cildin dönüm noktasıdır. Bölüm 1 bir bilgisayarın neler yapabileceğini sordu, Bölüm 6 durma problemini buldu. Şimdi cevap, Hilbert'in 1900'de sorduğu tam sayılarla ilgili bir soruya kadar uzanıyor. @thm:mrdp-tenth gereğince, tam sayı katsayılı bir polinom denkleminin çözümü olup olmadığına karar veren bir program yoktur. İspat yetmiş yıl ve dört adım aldı (@fig:mrdp-history).

::: figure fig:mrdp-history {fig=f5-mrdp-history width=1.0}
Hilbert'in 1900 tarihli probleminden teoreme uzanan bir zaman çizgisi. Davis'in normal biçimi 1953'te, Julia Robinson'ın hipotezi 1952'de geldi. Davis, Putnam ve Robinson 1961'de h.s. kümelerin üstel Diofant olduğunu ispatladı, Matiyasevich 1970'te hipotezi ispatladı. Sonraki makaleler 1976'da asal polinomu, 1984'te yazmaç ispatını verdi.
:::

## Yazmaç makinelerinden ispat

Jones ve Matiyasevich, bir yazmaç makinesinin bütün bir çalışmasını birkaç büyük sayının basamakları olarak yazdı [@jonesmatiyasevich1984]. Onların ispatı formüllerden ve sınırlı niceleyici teoreminden kaçınır.

$I_1, \dots, I_n$ programı (@def:rgm-program), $\mathrm{halt}$ içermiyorsa ve her $\mathrm{dec}(r, k)$ komutunun $k$ atlama hedefi $1, \dots, n + 1$ içinde yer alıyorsa *normal biçimdedir*. Her program, aynı durma girdileriyle normal biçime getirilebilir. $\mathrm{halt}$ komutunu, programın hiç kullanmadığı bir $z$ yazmacı için $\mathrm{dec}(z, n + 1)$ ile, $1, \dots, n$ dışına giden her atlamayı da $n + 1$'e atlamayla değiştirin. O zaman çalışma, ancak ve ancak $n + 1$. satıra ulaşırsa durur (@def:rgm-configuration).

$s$ adımlı bir çalışmayı, $(\ell_t; r_{0, t}, \dots, r_{m, t})$ konfigürasyonlarını ve $B = 2^K$ tabanını sabitleyin. Her $t$ adımını $B^t$ yerine koyun: $I = \sum_{t \le s} B^t$, $R_j = \sum_t r_{j, t} B^t$ olsun; $Z_j$ sayısının basamağı $r_{j, t} > 0$ olan yerde $1$ olsun; $L_i$ sayısının basamağı $\ell_t = i$ olan yerde $1$ olsun. $\mathrm{dec}(r, k)$ içeren bir $i$ satırı için, $M_i$ sayısının basamağı $\ell_t = i$ ve $r_{r, t} > 0$ olan yerde $1$ olsun ve $X_i = L_i + Z_r - 2 M_i$ alın.

::: proposition prop:mrdp-register (Bir çalışmanın aritmetikleştirilmesi) {lean="none: the proof codes a run of a register machine in digits, and it is long"}
$I_1, \dots, I_n$, $R_0, \dots, R_m$ yazmaçlı normal biçimde bir program olsun ve $x \in \mathbb{N}^k$ için $j = 0$ ve $j > k$ iken $x_j = 0$ olsun. $x$ girdisi üzerindeki çalışma ancak ve ancak aşağıdakileri sağlayan $s$, $K$, $B$, $I$, $R_j$, $Z_j$, $L_i$, $M_i$ ve $X_i$ varsa $n + 1$. satıra ulaşır:

1. $B = 2^K$, $B / 2 > n + 1$ ve her $j$ için $B / 2 > x_j$;
2. $1 + (B - 1) I = B^{s + 1}$;
3. $R_j \preceq (B/2 - 1) I$;
4. $L_i, Z_j, M_i, X_i \preceq I$;
5. $L_1 + \cdots + L_{n + 1} = I$ ve $L_{n + 1} = B^s$;
6. $\mathrm{dec}(r, k)$ içeren her $i$ satırı için $L_i + Z_r = 2 M_i + X_i$;
7. $(B/2) Z_j \preceq R_j + (B/2 - 1) I \preceq (B/2) Z_j + (B/2 - 1) I$;
8. $L_j = [j = 1] + B S_j$; burada $S_j$ toplamı, $i = j - 1$ olan her $\mathrm{inc}$ için $L_i$'yi, $i = j - 1$ olan her $\mathrm{dec}$ için $M_i$'yi ve $i$ satırındaki her $\mathrm{dec}(r, j)$ için $L_i - M_i$'yi toplar;
9. $R_j + B \sum M_i \equiv x_j + B R_j + B \sum L_i \pmod{B^{s + 1}}$; toplamlar, solda $R_j$'nin $\mathrm{dec}$ komutu, sağda $\mathrm{inc}(j)$ olan $i$ satırları üzerindendir.
:::

::: proof
Çalışma $s$ adım sonra $n + 1$. satıra ulaşırsa, yukarıdaki sayıları her $j$ için $B / 2 > n + 1$ ve $B / 2 > x_j + s$ olacak biçimde alın; böylece $R_j$'nin her basamağı $B/2$'nin altında kalır. O zaman her koşul basamak basamak sağlanır. (2) bir geometrik seriyi toplar. (6), $[\ell] + [r > 0] = 2 [\ell \wedge r > 0] + [\text{yalnızca biri}]$ eşitliğidir. (7), $r_{j, t} + B/2 - 1$ basamağının $K - 1$ numaralı bitinin ancak ve ancak $r_{j, t} > 0$ ise $1$ olduğunu söyler. (8), $t + 1$ adımının nereden geldiğini, (9) ise $r_{j, t + 1} + [\text{dec}] = r_{j, t} + [\text{inc}]$ ve $r_{j, 0} = x_j$ olduğunu söyler.

Karşıtını yalnızca taslak olarak veriyoruz; ayrıntılar [@jonesmatiyasevich1984] içindedir. (2) gereğince sayıların basamakları $0, \dots, s$ yerlerindedir. (4) ve (5) gereğince her $t$ yerinde $L_i$ içindeki basamağı $1$ olan tek bir $i$ vardır; ona $\ell_t$ diyelim. (3) gereğince $R_j$'nin basamakları $B/2$'nin altındadır, (1) gereğince her $x_j$ de öyledir. Bu yüzden (7) ve (9) içindeki toplamlarda elde yoktur, (8) için de aynısını (1) sağlar. Sonra (7), $Z_j$'yi $r_{j, t} > 0$ göstergesi yapar, (6) ise $M_i$'yi $\ell_t = i$ ve $r_{r, t} > 0$ göstergesi yapar. $(\ell_t; r_{0, t}, \dots)$ değerinin çalışmanın $t$ adımındaki konfigürasyonu olduğu değişmezi ile $t$ üzerinde tümevarım yaparsak, (8) ve (9) $t + 1$ adımını verir. (5) gereğince $n + 1$. satıra $s$ adımında ulaşılır.
:::

::: proof (@thm:mrdp-mrdp için ikinci ispat)
$A \subseteq \mathbb{N}^k$ h.s. olsun. @def:cenum-ce gereğince bu küme kısmi bir hesaplanabilir fonksiyonun tanım kümesidir; yani bir program tam olarak $A$ içindeki girdilerde durur (@def:rgm-computable). Programı normal biçime getirin. @prop:mrdp-register içinde $\preceq$, @prop:mrdp-binomial gereğince Diofant'tır; $2^K$ ve $B^{s + 1}$ ise @thm:mrdp-exponential gereğince Diofant'tır. Diğer koşullar polinom denklemleri ve denkliklerdir ve bilinmeyenlerin sayısı yalnızca programa bağlıdır. Böylece $A$, bir Diofant bağıntısının izdüşümüdür ve @prop:mrdp-closure ispatı bitirir.
:::

::: algorithm alg:mrdp-arithmetize (Bir çalışmanın sayıları)
Girdi: normal biçimde bir program, bir $x$ girdisi ve bir adım sınırı.

1. Programı çalıştırın. Sınır içinde $n + 1$. satıra ulaşmazsa durun.
2. $B/2 > n + 1$ ve $B/2 > x_j + s$ koşullarını sağlayan en küçük $K$'yi seçin ve her sayıyı basamaklarından, $s$ adımından başlayarak kurun.
3. @prop:mrdp-register içindeki (1)'den (9)'a kadar olan koşulları kontrol edin.
:::

Go paketindeki `Arithmetize` bu adımları uygular. `EvenNormal`, $\mathrm{dec}(1, 4)$, $\mathrm{dec}(1, 2)$, $\mathrm{dec}(2, 1)$ programıdır ve ancak ve ancak girdi çift sayıysa $4$. satıra ulaşır. $4$ girdisinde $s = 7$ adım atar, dolayısıyla $K = 5$ ve $B = 32$ olur (@fig:mrdp-register). $R_1$'in tek bir basamağını değiştirmek (9) koşulunu bozar ve `Check` bunu bildirir.

::: figure fig:mrdp-register {fig=f5-mrdp-register width=1.0}
`EvenNormal` programının $4$ girdisi üzerindeki çalışması; $B = 32$ tabanında, her $t = 0, \dots, 7$ adımı için bir sütun. $R_1$ satırının basamakları $4, 3, 2, 2, 1, 0, 0, 0$'dır, yani $R_1 = 1\,116\,260$. $L_1, L_2, L_3, L_4$ satırları her adımın satırını işaretler; $Z_1$, $M_1$, $X_1$ ise (6) ve (7) koşullarını izler.
:::

::: check chk:mrdp-theorem
1. İlk ispatta hangi adım sınırlı niceleyici teoremini kullanır?
2. @fig:mrdp-register içinde $L_1$ ve $M_1$ sayılarının basamaklarını okuyun.
3. Normal biçim neden programın hiç kullanmadığı bir yazmaç kullanır?
:::

---
title: Teklik, bileşke ve limitler
source: content/F6-category-theory/06-adjunctions/05-adj-preserves.md
source_hash: "a4352ddb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda üç genel olgu ispatlanır. Bir funktörün, izomorfizma farkıyla, en çok bir sol eşleniği vardır. Eşlenikliklerin bileşkesi alınabilir. Bir sağ eşlenik limitleri, bir sol eşlenik kolimitleri korur. Üçüncü olgu, bir eşleniğin varlığı için ana testtir.

## Eşlenikler tektir

::: theorem thm:adj-unique (Eşlenikler tektir)
$G \colon \mathcal{D} \to \mathcal{C}$ bir funktör olsun ve $F$ ile $F'$ onun, $\eta$ ve $\eta'$ birimlerine sahip iki sol eşleniği olsun. O zaman her $X$ nesnesi için $G(\theta_X) \circ \eta_X = \eta'_X$ olacak şekilde tek bir $\theta \colon F \Rightarrow F'$ doğal izomorfizması vardır. Aynı biçimde, bir funktörün iki sağ eşleniği doğal olarak izomorftur.
:::

::: proof
@thm:adj-universal-arrows gereğince $(F(X), \eta_X)$ ve $(F'(X), \eta'_X)$ ikisi de $X$'ten $G$'ye evrensel oklardır. Bu yüzden $G(\theta_X) \circ \eta_X = \eta'_X$ olacak şekilde tek bir $\theta_X \colon F(X) \to F'(X)$ ve $G(\theta'_X) \circ \eta'_X = \eta_X$ olacak şekilde tek bir $\theta'_X \colon F'(X) \to F(X)$ vardır. O zaman $G(\theta'_X \circ \theta_X) \circ \eta_X = \eta_X$ olur ve $1_{F(X)}$ de aynı özelliğe sahiptir, dolayısıyla teklik gereğince $\theta'_X \circ \theta_X = 1_{F(X)}$ olur. Aynı biçimde $\theta_X \circ \theta'_X = 1_{F'(X)}$ olur ve $\theta_X$ bir izomorfizmadır.

Doğallık için $u \colon X \to X'$ alalım. $\eta$ ve $\eta'$ doğal olduğundan şunlar geçerlidir:
$$ G(F'(u) \circ \theta_X) \circ \eta_X = G(F'(u)) \circ \eta'_X = \eta'_{X'} \circ u , $$
$$ G(\theta_{X'} \circ F(u)) \circ \eta_X = G(\theta_{X'}) \circ \eta_{X'} \circ u = \eta'_{X'} \circ u . $$
$F'(u) \circ \theta_X$ ve $\theta_{X'} \circ F(u)$ ikisi de $G(h) \circ \eta_X = \eta'_{X'} \circ u$ koşulunu sağlayan $h \colon F(X) \to F'(X')$ morfizmalarıdır, bu yüzden eşittirler. Sağ eşlenikler için olan ifade, $F$'den $Y$ nesnelerine giden evrensel oklarla kurulan dual ifadedir.
:::

::: lean thm:adj-unique
:::

Bu yüzden bir funktörün sol eşleniğinden söz edebiliriz. Bir sol eşleniğin her tanımı, birimleri koruyan tek bir izomorfizma farkıyla aynı nesneyi verir. Örneğin $S$ üzerinde serbest bir Abel grubu $\mathbb{Z}^{(S)}$ olarak, serbest grubun komütatör alt grubuna göre bölüm grubu olarak ya da $S$ üzerinde serbest $\mathbb{Z}$-modül olarak kurulabilir. Bu üç kurulumun her birinin aynı unutkan funktörün bir sol eşleniği olduğu bilindiğinde, @thm:adj-unique hiçbir hesap gerektirmeden bunların örtüştüğünü söyler.

## Eşlenikliklerin bileşkesi

::: proposition prop:adj-compose (Eşlenikliklerin bileşkesi)
$F \colon \mathcal{C} \to \mathcal{D}$ ve $F' \colon \mathcal{D} \to \mathcal{E}$ funktörleri, $F \dashv G$ ve $F' \dashv G'$ eşlenikliklerine sahip olsun. O zaman $F' \circ F \dashv G \circ G'$ olur; birebir örten fonksiyon şudur:
$$ \mathcal{E}(F'(F(X)), Z) \xrightarrow{\ \varphi'\ } \mathcal{D}(F(X), G'(Z)) \xrightarrow{\ \varphi\ } \mathcal{C}(X, G(G'(Z))) . $$
:::

::: proof
İki birebir örten fonksiyonun bileşkesi birebir örtendir. $u \colon X_1 \to X$, $h \colon F'(F(X)) \to Z$ ve $k \colon Z \to Z_1$ için, $\varphi'$ ile ilgili @eq:adj-natural eşitliği, $u$ yerine $F(u)$ konularak, $\varphi'(k \circ h \circ F'(F(u))) = G'(k) \circ \varphi'(h) \circ F(u)$ verir. Sonra $\varphi$ ile ilgili @eq:adj-natural eşitliği, $k$ yerine $G'(k)$ konularak şunu verir:
$$ \varphi(\varphi'(k \circ h \circ F'(F(u)))) = G(G'(k)) \circ \varphi(\varphi'(h)) \circ u , $$
bu da bileşke için @eq:adj-natural eşitliğidir.
:::

::: lean prop:adj-compose
:::

Üç örnek, @prop:adj-compose önermesi ile @thm:adj-unique teoreminin birlikte nasıl işlediğini gösterir.

1. Serbest grup funktörü $F \colon \mathsf{Set} \to \mathsf{Grp}$, unutkan funktör $U$'nun sol eşleniğidir ve değişmelileştirme, $I \colon \mathsf{Ab} \to \mathsf{Grp}$ içermesinin sol eşleniğidir (@prop:adj-abelianization). Böylece $S \mapsto F(S)^{\mathrm{ab}}$, Abel gruplarının unutkan funktörü olan $U \circ I$'nın sol eşleniğidir. Serbest Abel grubu $\mathbb{Z}^{(S)}$ da aynı funktörün sol eşleniğidir (@ex:adj-free-three). @thm:adj-unique gereğince, her $s$ harfinin sınıfını $e_s$'ye gönderen izomorfizma ile $F(S)^{\mathrm{ab}} \cong \mathbb{Z}^{(S)}$ olur.
2. Grup halkası, tersinir elemanlar funktörünün sol eşleniğidir (@sec:adj-gallery). Bu yüzden $S \mapsto \mathbb{Z}[F(S)]$, $R^{\times}$'ı bir küme olarak gören $R \mapsto R^{\times}$ funktörünün sol eşleniğidir. Bir $\mathbb{Z}[F(S)] \to R$ halka homomorfizması, $S$'den $R$'nin tersinir elemanlarına giden bir fonksiyondur. $S = \{x\}$ için $F(S) \cong \mathbb{Z}$ olur ve $\mathbb{Z}[\mathbb{Z}]$ halkası, değişmeli bir $R$ halkasına giden homomorfizmaları $R$'nin tersinir elemanları olan Laurent polinomları halkası $\mathbb{Z}[x, x^{-1}]$'dir.
3. $Y$ ve $Y'$ kümeleri için $(- \times Y) \times Y'$ funktörü, @prop:adj-exponential iki kez kullanılarak, $((-)^{Y'})^Y$ funktörünün sol eşleniğidir. Bu funktör $- \times (Y \times Y')$ ile izomorftur ve o da $(-)^{Y \times Y'}$ funktörünün sol eşleniğidir. Sağ eşlenikler için @thm:adj-unique gereğince $(Z^{Y'})^Y \cong Z^{Y \times Y'}$ olur ve bu izomorfizma $Z$'de doğaldır.

## Sağ eşlenikler limitleri korur

::: theorem thm:adj-preserves-limits (Sağ eşlenikler limitleri korur)
$F \dashv G$ bir eşleniklik olsun ve $G \colon \mathcal{D} \to \mathcal{C}$ olsun. O zaman $G$, $\mathcal{D}$'de var olan her limiti korur ve $F$, $\mathcal{C}$'de var olan her kolimiti korur.
:::

::: proof
$D \colon J \to \mathcal{D}$, limiti $(L, p)$ olan bir diyagram olsun. $G$ bir funktör olduğundan $(G(L), G p)$, $G \circ D$ üzerinde bir koni olur. $(T, t)$, $G \circ D$ üzerinde bir koni olsun ve $t_i \colon T \to G(D(i))$ olsun. $J$ içindeki $u \colon i \to j$ için @eq:adj-natural-inverse eşitliği şunu verir:
$$ D(u) \circ \varphi^{-1}(t_i) = \varphi^{-1}(G(D(u)) \circ t_i) = \varphi^{-1}(t_j) , $$
dolayısıyla $\varphi^{-1}(t_i) \colon F(T) \to D(i)$ devrikleri $D$ üzerinde bir koni oluşturur. $v \colon T \to G(L)$ için @eq:adj-natural-inverse eşitliği $\varphi^{-1}(G(p_i) \circ v) = p_i \circ \varphi^{-1}(v)$ verir. $\varphi^{-1}$ birebir olduğundan, $G(p_i) \circ v = t_i$ eşitliği ancak ve ancak $p_i \circ \varphi^{-1}(v) = \varphi^{-1}(t_i)$ ise geçerlidir. @def:lim-limit gereğince, bütün $i$ için $p_i \circ m = \varphi^{-1}(t_i)$ olacak şekilde tek bir $m \colon F(T) \to L$ vardır. Böylece $v = \varphi(m)$, bütün $i$ için $G(p_i) \circ v = t_i$ koşulunu sağlayan tek morfizmadır ve $(G(L), G p)$, $G \circ D$'nin bir limitidir. $F$ için olan ifade dual ifadedir.
:::

::: lean thm:adj-preserves-limits
:::

@fig:adj-preserves içindeki resim ispatı, $X$'te doğal olan birebir örten fonksiyonlardan oluşan bir zincir olarak yazar. Birinci ve üçüncü fonksiyon eşleniklikten, ikincisi ise @prop:lim-representation içindeki gibi limitten gelir.

::: figure fig:adj-preserves {fig=f6-adj-preserves width=0.9}
Bir sağ eşleniğin limitleri koruduğunun ispatı, birebir örten fonksiyonlardan oluşan bir zincir olarak. $F \dashv G$ olsun ve $D$, $F$'nin hedef kategorisinde limiti olan bir diyagram olsun. $X \to G(\lim D)$ morfizmaları, eşleniklik yoluyla $F(X) \to \lim D$ morfizmalarına karşılık gelir ve bunlar da limit yoluyla $F(X)$'ten $D$ üzerindeki konilere karşılık gelir. Her bacaktaki eşleniklik yoluyla bunlar, $X$'ten $G \circ D$ üzerindeki konilere karşılık gelir. Böylece $G(\lim D)$, $G(p_i)$ bacaklarıyla birlikte $G \circ D$'nin bir limitidir. Program, sonlu kümeler üzerinde $- \times Y \dashv (-)^Y$ eşlenikliğini, $Y = \{0, 1\}$ ile ve $B = \{0, \dots, 5\}$'ten $C = \{0, 1, 2\}$'ye giden $f(b) = b \bmod 3$ ve $g(b) = 2b \bmod 3$ paralel çiftini alır. En çok $2$ elemanlı her $X$ kümesi için zincirin dört kümesini kurar ve aynı büyüklükte olduklarını kontrol eder. $E$ eşitleyici olmak üzere her $h \colon X \to E^Y$ için, $B^Y$ içine giden $x \mapsto (y \mapsto h(x)(y))$ bacağının, $X$'ten $G \circ D$ üzerinde bir koni olduğunu da kontrol eder.
:::

Bu, Bölüm 5'teki bir örüntüyü açıklar. $U \colon \mathsf{Grp} \to \mathsf{Set}$ unutkan funktörünün bir sol eşleniği vardır, bu yüzden limitleri korur. @prop:lim-grp-creates bunu elle göstermişti. Aynısı halkaların, modüllerin ve Abel gruplarının unutkan funktörleri için de geçerlidir. @fig:adj-preserves içindeki $(-)^Y$ funktörü, $f$ ve $g$'nin $E = \{0, 3\}$ eşitleyicisini korur: bir $Y \to B$ fonksiyonunun iki bileşkesi ancak ve ancak değerleri $E$ içinde ise eşittir. Öbür yönde, değişmelileştirme bir sol eşleniktir, bu yüzden bir $G \ast H$ serbest çarpımının değişmelileştirmesi, Abel gruplarının koçarpımı olan $G^{\mathrm{ab}} \oplus H^{\mathrm{ab}}$ olur.

Limitin kendisi de bir eşleniktir. $\Delta \colon \mathcal{C} \to \mathcal{C}^J$, bir nesneyi sabit diyagrama göndersin. $D$ üzerinde tepe noktası $T$ olan bir koni, bir $\Delta(T) \Rightarrow D$ doğal dönüşümüdür. Dolayısıyla limit tanımı $\mathcal{C}^J(\Delta(T), D) \cong \mathcal{C}(T, \lim D)$ olduğunu söyler. $J$ biçimindeki her diyagramın limiti varsa $\Delta \dashv \lim$ olur ve aynı biçimde $\operatorname{colim} \dashv \Delta$ olur. İki nesneli ayrık bir $J$ için bu, @sec:adj-gallery içindeki $\Delta \dashv \times$ eşlenikliğidir.

## Eşleniği olmayan funktörler

Boş diyagramın limiti son nesne, kolimiti başlangıç nesnesidir. Bu yüzden bir sağ eşlenik son nesneyi son nesneye, bir sol eşlenik başlangıç nesnesini başlangıç nesnesine gönderir. Bu, bazı funktörlerin eşleniği olmadığının hızlı ispatlarını verir.

1. $U \colon \mathsf{Grp} \to \mathsf{Set}$ unutkan funktörünün sağ eşleniği yoktur. Aşikâr grup $\mathsf{Grp}$ içinde başlangıç nesnesidir ama $U$ onu tek noktalı bir kümeye gönderir ve bu küme $\mathsf{Set}$ içinde başlangıç nesnesi değildir.
2. $F \colon \mathsf{Set} \to \mathsf{Grp}$ serbest grup funktörünün sol eşleniği yoktur. Tek noktalı küme $\mathsf{Set}$ içinde son nesnedir ama $F$ onu $\mathbb{Z}$'ye gönderir ve $\mathbb{Z}$, $\mathsf{Grp}$ içinde son nesne değildir.
3. Cisimlerden kümelere giden unutkan funktörün sol eşleniği yoktur. Bir sol eşlenik boş kümeyi başlangıç nesnesi olan bir cisme gönderirdi ve @prop:lim-fields gereğince başlangıç nesnesi olan bir cisim yoktur. Bu, @sec:adj-free içindeki argümanın yeni dildeki hâlidir.

Çarpımlar daha ince bir test verir. Buradan sonra $D \colon \mathsf{Set} \to \mathsf{Top}$, bir diyagram değil, @prop:adj-discrete-indiscrete içindeki ayrık funktördür. Bu bir sol eşleniktir, dolayısıyla kolimitleri korur. Son nesneyi ve sonlu çarpımları korur, çünkü ayrık uzayların sonlu çarpımı ayrıktır. Ama sonsuz çarpımları korumaz. $\{0, 1\}$ ayrık uzaylarının $\mathsf{Top}$ içindeki $\{0, 1\}^{\mathbb{N}}$ çarpımı çarpım topolojisine sahiptir. Bu topolojide her temel açık küme yalnızca sonlu sayıda koordinatı sabitler, bu yüzden hiçbir nokta açık değildir. $D$ bu çarpımı korusaydı, $D(\{0, 1\}^{\mathbb{N}})$'den bu çarpıma giden ve noktalar üzerinde birim fonksiyon olan dönüşüm bir homeomorfizma olurdu. Dolayısıyla $D$ bir sağ eşlenik değildir.

@thm:adj-preserves-limits teoreminin karşıtı neredeyse doğrudur. Freyd'in eşlenik funktör teoremi, limitleri koruyan ve tam, yerel olarak küçük bir kategoriden çıkan bir funktörün, bir büyüklük koşulunu, yani çözüm kümesi koşulunu sağlaması hâlinde bir sol eşleniği olduğunu söyler [@freyd1964]. Bölüm 7 bunu ispatlar.

::: check chk:adj-preserves
1. $\mathbb{Z}[S]$ polinom halkası, $\mathsf{CRing} \to \mathsf{Set}$ unutkan funktörünün sol eşleniğidir ve $\mathbb{Z}[S] \otimes \mathbb{Z}[T]$, $\mathsf{CRing}$ içinde bir koçarpımdır. @thm:adj-preserves-limits teoremini kullanarak $\mathbb{Z}[S] \otimes \mathbb{Z}[T] \cong \mathbb{Z}[S \sqcup T]$ olduğunu gösterin.
2. $I \colon \mathsf{Ab} \to \mathsf{Grp}$ içermesinin bir sağ eşleniği var mı? $\mathbb{Z} \oplus \mathbb{Z}$ koçarpımı üzerinde test edin.
3. $U \colon \mathsf{Top} \to \mathsf{Set}$ unutkan funktörünün iki eşleniği de vardır. Hangi limitleri ve kolimitleri korur?
:::

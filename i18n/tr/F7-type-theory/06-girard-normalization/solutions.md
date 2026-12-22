---
title: Çözümler
source: content/F7-type-theory/06-girard-normalization/solutions.md
source_hash: "0f2280f9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:girsn-candidates
1. $(\lambda x.x)\,y$ terimi $\mathrm{N}_0$ içindedir: indirgemeleri $(\lambda x.x)\,y$ ile ya da $y$ ile biter. $(\lambda x.x)\,(\lambda y.y)$ terimi $\mathrm{N}_0$ içinde değildir, çünkü $\lambda y.y$ soyutlamasına indirgenir.
2. $x\,y$ terimi nötrdür ve normaldir, bu yüzden indirgenmiş terimi yoktur ve CR3 onu her adayın içine koyar.
3. CR2 sağlanmaz: $(\lambda x.x)\,(\lambda y.y)$ nötrdür ve SN içindedir, ama indirgenmiş terimi $\lambda y.y$ nötr değildir.
:::

::: answer chk:girsn-interpretation
1. Hayır. Küme $\mathrm{SN} \to \mathrm{SN}$ kümesidir ve $\lambda x.x\,x \in \mathrm{SN}$ olur, ama $(\lambda x.x\,x)\,(\lambda x.x\,x)$ terimi $\Omega$'dır ve SN içinde değildir.
2. $[\![\forall Y.X]\!]\rho[X \mapsto R] = \bigcap_{S \in \mathcal{C}} R = R$ olur, çünkü $Y$ serbest olarak $X$ içinde bulunmaz. Böylece @prop:girsn-forall gereğince $[\![\forall X.\forall Y.X]\!]\rho = \bigcap_{R \in \mathcal{C}} R = \mathrm{N}_0$ olur.
3. @prop:girsn-substitution önermesinin 1. maddesi gereğince: iki değerleme, boş küme olan $\operatorname{FTV}(A)$ üzerinde aynıdır.
:::

## Çözümler

::: solution exr:girsn-sets
1. Aday değildir. CR3, $(\lambda x.x)\,y$ teriminde sağlanmaz: bu terim nötrdür ve tek indirgenmiş terimi olan $y$ kümenin içindedir. `ExampleUniverse` bunu gösterir.
2. Aday değildir. CR2, $(\lambda x.x)\,(\lambda y.y)$ teriminde ve onun indirgenmiş terimi $\lambda y.y$ için sağlanmaz.
3. Adaydır. CR1 tanımdan gelir. CR2 de sağlanır, çünkü bir terimin ve indirgenmiş teriminin normal biçimi aynıdır. CR3 için $M$ nötr olsun ve bütün indirgenmiş terimleri kümenin içinde olsun. O zaman $M \in \mathrm{SN}$ olur. $M$ normal ise normal biçimi $M$'dir ve bu nötrdür. Değilse normal biçimi bir indirgenmiş terimin normal biçimidir ve bu $\lambda x.\lambda y.y$ değildir.
4. Aday değildir. CR3, $(\lambda z.z)^4\,x$ teriminde sağlanmaz. Bu terim, $\lambda z.z$ teriminin dört kopyasının art arda $x$'e uygulanmasıdır ve $(\lambda z.z)\,((\lambda z.z)\,(\cdots\,x))$ diye yazılır. Terim nötrdür ve $\nu = 4$ olur. İndirgenmiş terimlerinin her birinde üç kopya vardır ve $\nu = 3$ olur.
:::

::: solution exr:girsn-universe
$(\lambda x.x\,x)\,(\lambda y.y)$ teriminin evreni bu terim, $(\lambda y.y)\,(\lambda y.y)$ ve $\lambda y.y$ terimleridir ve hiçbiri $\mathrm{N}_0$ içinde değildir: soyutlama nötr değildir ve iki uygulama ona indirgenir. $(\lambda x.\lambda y.y)\,((\lambda z.z)\,w)$ teriminin evreni bu terim, $(\lambda x.\lambda y.y)\,w$ ve $\lambda y.y$ terimleridir ve aynı nedenle hiçbiri $\mathrm{N}_0$ içinde değildir. $x\,((\lambda y.y)\,z)$ teriminin evreninde iki terim de, yani verilen terim ve $x\,z$, $\mathrm{N}_0$ içindedir: ikisi de nötrdür ve her indirgenmiş terimin baş değişkeni $x$'tir.
:::

::: solution exr:girsn-arrow-example
$N \in \mathrm{N}_0$ olsun. $(\lambda x.x\,x)\,N$ terimi nötrdür. Bu yüzden $\mathrm{N}_0$ için CR3 gereğince indirgenmiş terimlerinin $\mathrm{N}_0$ içinde olması yeter ve $\nu(N)$ üzerinde tümevarım kullanırız. İndirgenmiş terimleri, $N \to_\beta N'$ olan $(\lambda x.x\,x)\,N'$ terimleri ile $N\,N$ terimidir. Birincisi tümevarım hipotezi gereğince $\mathrm{N}_0$ içindedir. $N\,N$ terimi SN içindedir: $N$ hiçbir zaman bir soyutlamaya indirgenmediği için $N\,N$ indirgemesi kökte bir redeks oluşturmaz, yani $N$'nin iki kopyasının indirgemelerinden oluşur. Aynı nedenle hiçbir zaman bir soyutlamayla bitmez. Böylece $N\,N \in \mathrm{N}_0$ olur. İkinci kısım için $\lambda x.x\,x \in \mathrm{SN}$ ve $(\lambda x.x\,x)\,(\lambda x.x\,x) = \Omega \notin \mathrm{SN}$ olur.
:::

::: solution exr:girsn-church-steps
$z : B$ olsun ve $M = (\Lambda X.\lambda x{:}X.x)\,[B]\,((\Lambda Y.\lambda y{:}Y.y)\,[B]\,z)$ olsun; tipi $B$'dir. İndirgeme önce ilk $\beta\forall$-redeksini, sonra ikincisini, sonra da $\beta$-redeksi $(\lambda x{:}B.x)\,((\lambda y{:}B.y)\,z)$ terimini indirger ve $(\lambda y{:}B.y)\,z$ elde edilir. Dört terimin silinmiş hâlleri $(\lambda x.x)\,((\lambda y.y)\,z)$, aynısı iki kez daha ve $(\lambda y.y)\,z$ terimleridir: bir adım. İki $\beta\forall$-adımı $\Lambda$ değerini $2$'den $1$'e ve $0$'a indirir, $\beta$-adımı ise $0$'da bırakır.
:::

::: solution exr:girsn-k
$R$ ve $S$ aday olsun. $N \in R$ için $\lambda y.N$ terimi, @lem:girsn-abstraction gereğince $S \to R$ içindedir, çünkü yeniden adlandırmadan sonra $y$, $N$ içinde serbest olmadığından her $P \in S$ için $N[y := P] = N \in R$ olur. Böylece $x[x := N] = N$ eşitliği, lemma yine kullanılarak, $\lambda x.\lambda y.x \in R \to (S \to R)$ sonucunu verir. Bu her $R$ ve $S$ için geçerlidir, yani terim iki kesişimin de içindedir. $\lambda x.\lambda y.y$ için $R = \mathrm{N}_0$, $S = \mathrm{SN}$, $N = x \in \mathrm{N}_0$ ve $P = \lambda z.z \in \mathrm{SN}$ alın. $(\lambda x.\lambda y.y)\,x\,(\lambda z.z)$ terimi $\lambda z.z$ soyutlamasına indirgenir, bu yüzden $\mathrm{N}_0$ içinde değildir.
:::

::: solution exr:girsn-neutral
Nötr terimler $x$, $x\,(\lambda y.y)$, $(\lambda x.\lambda y.y)\,z$ ve $(\lambda x.x\,x)\,y$ terimleridir: bir değişken ve üç uygulama. $\lambda x.x$ ve $\lambda x.(\lambda y.y)\,x$ terimleri soyutlamadır. Bir terimin boş indirgemesi terimin kendisinde biter, bu yüzden hiçbir soyutlama $\mathrm{N}_0$ içinde değildir. $x$ ve $x\,(\lambda y.y)$ terimleri normaldir ve soyutlama değildir, bu yüzden $\mathrm{N}_0$ içindedirler. $(\lambda x.x\,x)\,y$ teriminin tek indirgenmiş terimi normal olan $y\,y$'dir, bu yüzden $\mathrm{N}_0$ içindedir. $(\lambda x.\lambda y.y)\,z$ terimi nötrdür, ama $\lambda y.y$ soyutlamasına indirgenir, bu yüzden $\mathrm{N}_0$ içinde değildir.
:::

::: solution exr:girsn-cr-graph
$\lambda z.z$ ve $\lambda u.u$ yalnızca bağlı değişkenin adıyla ayrıldığı için ikisine de $I$ yazın; böylece $M = (\lambda x.x\,y)\,(I\,(I\,w))$ olur. Çizgede altı terim vardır. $M$ teriminin iki indirgenmiş terimi vardır: dış redeksten $I\,(I\,w)\,y$, $I\,(I\,w)$ içindeki iki redeksten herhangi birinden $(\lambda x.x\,y)\,(I\,w)$. $I\,(I\,w)\,y$ teriminin iki redeksi de $I\,w\,y$ verir. $(\lambda x.x\,y)\,(I\,w)$ teriminin indirgenmiş terimleri $I\,w\,y$ ve $(\lambda x.x\,y)\,w$ terimleridir. $I\,w\,y$ ve $(\lambda x.x\,y)\,w$ terimlerinin her birinin tek indirgenmiş terimi normal olan $w\,y$'dir. Böylece $\nu(w\,y) = 0$, onun üstündeki iki terimde $\nu = 1$, $M$'nin iki indirgenmiş teriminde $\nu = 2$ ve $\nu(M) = 3$ olur. Altı terimin hepsi uygulamadır, yani nötrdür. $R$ bir aday olsun. CR3, hiç indirgenmiş terimi olmayan $w\,y$ terimini $R$'ye koyar. Sonra $I\,w\,y$ ve $(\lambda x.x\,y)\,w$ terimlerinin bütün indirgenmiş terimleri $R$ içindedir, bu yüzden CR3 onları da koyar. Sonra CR3, $M$'nin iki indirgenmiş terimini ve en sonda $M$'yi koyar. Sıra, artan $\nu$ sırasıdır.
:::

::: solution exr:girsn-tait-agree
$A$ üzerinde tümevarımla. Bir atom için $[\![X]\!]\rho = \mathrm{SN} = \mathrm{Red}_X$ olur. $A \to B$ için iki taraf da, $A$ kümesindeki her $N$ için $M N$ terimi $B$ kümesinde olan $M$ terimlerinin kümesidir. Tümevarım hipotezi $A$ ve $B$ kümelerini eşit yapar. Sonra @prop:girsn-arrow, @prop:stlc-reducible-sn önermesinin $A \to B$ durumudur, @lem:girsn-abstraction, @lem:stlc-abstraction lemmasıdır ve $\forall$ durumları olmadan ve bu $\rho$ için @thm:girsn-adequacy, @thm:stlc-tait teoremidir.
:::

::: solution exr:girsn-reach
1. CR1 tanımdan gelir. CR2 için, $M$ teriminin bir $M'$ indirgenmiş teriminin bir indirgemesinin başına $M \to_\beta M'$ adımı konunca $M$'nin bir indirgemesi elde edilir. CR3 için $M$ nötr olsun ve bütün indirgenmiş terimleri $R_E$ içinde olsun. O zaman $M \in \mathrm{SN}$ olur. Boş indirgeme $M$'de biter ve bu bir soyutlama olmadığı için $E$ içinde değildir. $M$'nin her diğer indirgemesi bir indirgenmiş terimden sürer, bu yüzden $E$ içinde bitmez.
2. $E$ bütün soyutlamaların kümesi ise bu, $\mathrm{N}_0$ tanımıdır. $E$ boş ise koşul her terim için sağlanır.
3. $E = \{\lambda a.a\}$ ve $E' = \{\lambda a.\lambda b.b\}$ alın. $\lambda a.\lambda b.b$ terimi $R_E$ içindedir, $R_{E'}$ içinde değildir ve $\lambda a.a$ terimi $R_{E'}$ içindedir, $R_E$ içinde değildir.
:::

::: solution exr:girsn-nu
$I = \lambda y.y$ ve $M = (\lambda x.x\,x)\,(I\,z)$ olsun. $M \to (I\,z)\,(I\,z) \to z\,(I\,z) \to z\,z$ indirgemesi üç adımdır. Daha uzun indirgeme yoktur: diğer ilk adım $(\lambda x.x\,x)\,z$ verir, sonra $z\,z$ olur ve $(I\,z)\,(I\,z)$ teriminden her adım iki redeksten birini kaldırır. Böylece $\nu(M) = 3$ olur ve `girsn -nu` komutu $6$ terimle $\nu = 3$ verir. $\overline{2}\,\overline{0} = (\lambda f.\lambda x.f\,(f\,x))\,(\lambda f.\lambda x.x)$ için en uzun indirgemelerden biri şudur:
$$ \overline{2}\,\overline{0} \to \lambda x.\overline{0}\,(\overline{0}\,x) \to \lambda x.\overline{0}\,(\lambda x'.x') \to \lambda x.\lambda x'.x', $$
Bu indirgeme üç adımdır. Normal sıra önce dıştaki $\overline{0}\,(\cdots)$ redeksini indirger, bu içteki redeksi atar ve iki adım yeter. `girsn -nu` komutu $4$ terimle $\nu = 3$ verir.
:::

::: solution exr:girsn-ack-steps
`girsn -ack 3,4` komutu $A(3, 4) = 125$ değerini $15\,765$ adımda, `girsn -ack 4,0` komutu $A(4, 0) = 13$ değerini $195$ adımda verir. $m = 3$ satırı boyunca adım sayısının değere oranı yaklaşık $7.4$, $14.7$, $30.4$, $62.2$ ve $126.1$ olur. Yani oran yaklaşık olarak değer kadar hızlı artar ve adımlar yaklaşık olarak değerin karesi gibi artar. $A(4, 1) = A(3, 13) = 2^{16} - 3 = 65\,533$ olur. Bu orana göre hesap, $10^5$'ten fazla sembolü olan terimler üzerinde $10^9$'dan fazla adım ister, çünkü $65\,533$ sayısının sayı terimi tek başına $1.3 \cdot 10^5$'ten fazla sembol içerir.
:::

::: solution exr:girsn-ack-stlc
$f : N_A \to N_A$ olan $G = \lambda f.\lambda n.n\,f\,(f\,\overline{1})$ teriminde $n$, $f$'ye ve $f\,\overline{1} : N_A$ terimine uygulanır. Böylece $n : (N_A \to N_A) \to N_A \to N_A = N_{N_A}$ ve $G : (N_A \to N_A) \to N_{N_A} \to N_A$ olur. $B = N_A \to N_A$ olan $B \to B$ tipi için $N_{N_A} = N_A$ gerekirdi. $N_{N_A}$ tipi, $N_A$'yı öz bir parça olarak içerir, bu yüzden iki tip farklıdır. $\mathrm{ack}$ içinde iki örnek impredikatifliği kullanır. $m\,[\mathrm{Nat} \to \mathrm{Nat}]$ ve $n\,[\mathrm{Nat}]$ içinde, $\mathrm{Nat} = \forall X.(X \to X) \to X \to X$ tipinin niceleyicisi, $\mathrm{Nat}$'ı içeren bir tiple örneklenir. Yukarıdaki basit tipleme için engel olan örnek $n\,[\mathrm{Nat}]$'tır, çünkü $n$'nin tipini sonucun tipine eşit yapar.
:::

::: solution exr:girsn-lean-cr2
@sec:girsn-lean içindeki `Girsn` ad alanında:

```lean
variable (App : T → T → T)

def Arrow (R S : T → Prop) : T → Prop :=
  fun m => ∀ n, R n → S (App m n)

theorem arrow_cr2 (hApp : ∀ m m' n, Step m m' → Step (App m n) (App m' n))
    (R S : T → Prop) (hS : Candidate Step Neutral S) :
    ∀ m m', Arrow App R S m → Step m m' → Arrow App R S m' :=
  fun m m' h hs n hn => hS.cr2 _ _ (h n hn) (hApp m m' n hs)
```

İspat, @prop:girsn-arrow önermesinin CR2 durumudur: `R` içindeki `n` için `App m n` terimi `S` içindedir ve `App m' n` terimine adım atar. Lean 4.36.0 ile dosya kontrolden geçer ve `#print axioms Girsn.arrow_cr2` hiç aksiyom bildirmez. CR1 için `R` içinde bir değişken gerekir. CR3 için $\nu$ üzerinde tümevarım gerekir, bu da `App m n` teriminin indirgenmiş terimlerini ve dolayısıyla `T` üzerinde daha fazla yapı ister.
:::

::: solution exr:girsn-closed
1. CR1 tanımdan gelir. Kapalı bir terimin indirgenmiş terimi kapalıdır, çünkü indirgeme serbest değişken eklemez ve SN içindeki bir terimin indirgenmiş terimi SN içindedir, bu yüzden CR2 sağlanır. $x$ değişkeni nötrdür ve indirgenmiş terimi yoktur, yani bütün indirgenmiş terimleri $S_c$ içindedir, ama $x$ kapalı değildir. Böylece CR3, $x$'te sağlanmaz.
2. CR1 ve CR2 boş küme için sağlanır, çünkü bunlar üyeleri hakkında önermelerdir. CR3, 1. maddedeki gibi $x$'te sağlanmaz. $\emptyset \to \mathrm{SN}$ koşulu her $N \in \emptyset$ için bir şey ister, bu yüzden her terim $\emptyset \to \mathrm{SN}$ içindedir, bunların arasında SN içinde olmayan $\Omega$ da vardır.
3. @prop:girsn-arrow içindeki CR1 ispatı, $M\,x \in S$ elde etmek için bir $x$ değişkenini $R$ içine koyar. @thm:girsn-girard ispatı, $N_i = x_i$ ile @thm:girsn-adequacy teoremini uygulamak için $x_i$ değişkenini $[\![A_i]\!]\rho$ içine koyar. İki adım da @def:girsn-candidate tanımından sonraki açıklama aracılığıyla CR3'ü kullanır.
:::

::: solution exr:girsn-adequacy-trace
$\Gamma = f : X \to X, x : X$ olsun. Türetimde yedi ayrı yargı vardır: iki kez kullanılan $\Gamma \vdash f : X \to X$ ve var ile $\Gamma \vdash x : X$, ${\to}\mathrm{E}$ ile $\Gamma \vdash f\,x : X$ ve $\Gamma \vdash f\,(f\,x) : X$, ${\to}\mathrm{I}$ ile $f : X \to X \vdash \lambda x.f\,(f\,x) : X \to X$ ve $\vdash \lambda f.\lambda x.f\,(f\,x) : (X \to X) \to X \to X$, bağlam boş olduğu için ${\forall}\mathrm{I}$ ile $\vdash \lambda f.\lambda x.f\,(f\,x) : \mathrm{Nat}$. $R$ bir aday olsun ve $\rho X = R$ olsun. $x$, $F$ içinde serbest olmasın ve $F \in R \to R$, $N \in R$ alın. Üç var durumu $F$, $N$ ve yine $F$ verir. İlk ${\to}\mathrm{E}$ durumu $F\,N \in R$ verir ve ikincisi $F\,(F\,N) \in R$ verir. Bu her $N \in R$ için geçerlidir, bu yüzden ilk ${\to}\mathrm{I}$ durumu, @lem:girsn-abstraction gereğince $\lambda x.F\,(F\,x) \in R \to R$ verir. Bu her $F \in R \to R$ için geçerlidir, bu yüzden ikinci ${\to}\mathrm{I}$ durumu, lemma yine kullanılarak $\lambda f.\lambda x.f\,(f\,x) \in (R \to R) \to R \to R$ verir. ${\forall}\mathrm{I}$ durumu bütün $R$ adaylarını alır ve terimi, @fig:girsn-interpretation içindeki kökte bulunan küme olan $\bigcap_{R \in \mathcal{C}} (R \to R) \to R \to R = [\![\mathrm{Nat}]\!]\rho$ içine koyar.
:::

::: solution exr:girsn-predicative
$d(A)$, $A$ içindeki $\forall$ sembollerinin sayısı olsun. $C$ içinde $\forall$ yoksa $d(A[X := C]) = d(A) < d(\forall X.A)$ olur. Bu yüzden $d(A)$ üzerindeki ve onun içinde $A$ üzerindeki özyineleme iyi temellidir. Her $\mathrm{Red}_A$ kümesi, aynı sırayla tümevarımla, bir adaydır. SN bir adaydır (@prop:girsn-sn-candidate), ok @prop:girsn-arrow ile ve kesişim, aile boş olmadığı için ($C = X$ alınabilir) @prop:girsn-forall önermesinin 1. maddesi ile adaydır. Bir $\theta$ yerine koymasının her tip değişkeni için $\forall$ içermeyen bir tip koyduğunu varsayın. F$_0$ sisteminde $x_1 : A_1, \dots, x_n : A_n \vdash M : B$ türetimi üzerinde tümevarımla şunu ispatlayın: böyle her $\theta$ ve her $N_i \in \mathrm{Red}_{A_i\theta}$ için $|M|[\vec{x} := \vec{N}] \in \mathrm{Red}_{B\theta}$. Değişken, ${\to}\mathrm{I}$ (@lem:girsn-abstraction ile) ve ${\to}\mathrm{E}$ durumları @thm:girsn-adequacy içindeki gibidir. $\forall X.A$ tipi için $X$'i, $Y \ne X$ olan hiçbir $\theta Y$ tipinde bulunmayacak biçimde yeniden adlandırın ve $\theta_X$, $X$'i sabit bırakan $\theta$ olsun; o zaman $(\forall X.A)\theta = \forall X.A\theta_X$ olur. ${\forall}\mathrm{I}$ durumunda $B = \forall X.A$ olur ve $X$ hiçbir $A_i$ içinde serbest değildir. $\forall$ içermeyen her $C$ için, $A_i\theta$'yı değiştirmeyen $\theta[X \mapsto C]$ ile hipotez terimi $\mathrm{Red}_{(A\theta_X)[X := C]}$ içine koyar, yani terim $\mathrm{Red}_{\forall X.A\theta_X}$ kesişiminin içindedir. ${\forall}\mathrm{E}$ durumunda $B = A[X := C]$ olur ve $C$ içinde $\forall$ yoktur. Hipotez terimi $\mathrm{Red}_{\forall X.A\theta_X} \subseteq \mathrm{Red}_{(A\theta_X)[X := C\theta]} = \mathrm{Red}_{B\theta}$ içine koyar, çünkü $C\theta$ içinde $\forall$ yoktur. $\theta$ birim yerine koyma olsun ve $N_i = x_i$ alın; bu terim CR3 gereğince her adayın içindedir. O zaman $|M| \in \mathrm{Red}_B \subseteq \mathrm{SN}$ olur ve @lem:girsn-erasure lemması $M \in \mathrm{SN}$ verir. $\forall$ maddesindeki kesişim, bütün adaylar üzerinde değil, $\forall$ içermeyen tiplerle indislenmiş bir aile üzerindedir; bu ailenin her kümesi $\forall X.A$ kümesinden önce tanımlanır. Böylece her $\mathrm{Red}_A$, Tait yönteminde olduğu gibi, kendisinden önce gelen kümelerden tanımlanır.
:::

::: solution exr:girsn-monotone
1. $A$ üzerinde tümevarımla, ifadedeki gibi bütün $\rho$, $\rho'$ ikilileri için birlikte. $A = X$ ise bulunuş pozitiftir ve $\rho X \subseteq \rho' X$ olur. $A = Y \ne X$ ise iki taraf da $\rho Y$'dir. $A = B \to C$ olsun ve $X$ negatif serbest bulunuşa sahip olmasın. O zaman $B$ pozitif bulunuşa, $C$ de negatif bulunuşa sahip değildir. Bu yüzden tümevarım hipotezi $[\![B]\!]\rho' \subseteq [\![B]\!]\rho$ ve $[\![C]\!]\rho \subseteq [\![C]\!]\rho'$ verir. $M \in [\![B \to C]\!]\rho$ ve $N \in [\![B]\!]\rho'$ olsun. O zaman $N \in [\![B]\!]\rho$ olur ve $M\,N \in [\![C]\!]\rho \subseteq [\![C]\!]\rho'$ elde edilir. Böylece $M \in [\![B \to C]\!]\rho'$ olur. $A = \forall Y.B$ olsun ve $Y$, $X$'ten farklı olacak biçimde yeniden adlandırılsın. Her $R$ adayı için $\rho[Y \mapsto R]$ ve $\rho'[Y \mapsto R]$ değerlemeleri $X$ dışında aynıdır ve tümevarım hipotezi $[\![B]\!]\rho[Y \mapsto R] \subseteq [\![B]\!]\rho'[Y \mapsto R]$ verir. $R$ üzerindeki kesişimler kapsamayı korur. Pozitif bulunuşun olmadığı durum, kapsamalar ters çevrilerek aynıdır; orada $A = X$ olamaz, çünkü $X$, $X$ içinde pozitiftir.
2. $(X \to Y) \to Y$ içinde $X$'in bulunuşu $X \to Y$ içinde negatiftir, bu yüzden bütün tipte pozitiftir. $\forall Y$ altında da pozitif kalır ve 1. madde uygulanır.
3. $\lambda x.x\,x$ terimi $\mathrm{N}_0 \to \mathrm{N}_0$ içindedir ve @exr:girsn-arrow-example alıştırması gereğince $\mathrm{SN} \to \mathrm{SN}$ içinde değildir. $\lambda x.\lambda y.y$ terimi $\mathrm{SN} \to \mathrm{SN}$ içindedir: $N \in \mathrm{SN}$ için $(\lambda x.\lambda y.y)\,N$ indirgemesi bir süre $N$'yi indirger ve sonra baş redeksi indirgeyebilir. Bu normal olan $\lambda y.y$ terimini verir, yani indirgeme sonludur. Terim $\mathrm{N}_0 \to \mathrm{N}_0$ içinde değildir, çünkü $x \in \mathrm{N}_0$ ve $(\lambda x.\lambda y.y)\,x$ terimi $\lambda y.y$ soyutlamasına indirgenir. Burada $X$, $X \to X$ içinde iki işaretle bulunur.
:::

::: solution exr:girsn-gallier1990
SN, $N_i \in \mathrm{SN}$ olan her $x\,N_1 \cdots N_k$ terimini içerir, çünkü bu terimin indirgemeleri $N_i$ terimlerinin indirgemeleridir. Üçüncü koşul için, $(\lambda x.P)\,N\,\vec{N}$ teriminin bir indirgemesi ya bir noktada baş redeksi indirger ve $P[x := N]\,\vec{N}$ teriminin bir indirgenmiş teriminden sürer. Ya da yalnızca $P$, $N$ ve $N_i$ terimlerini indirger ve bunların her biri SN içindedir. Bu yüzden sonsuz bir indirgeme olamaz. Doymuş kümelerin $S \to T$ oku için: bir $x$ değişkeni $S$ içindedir, bu yüzden $M \in S \to T$ ise $M\,x \in T \subseteq \mathrm{SN}$ ve $M \in \mathrm{SN}$ olur. $x\,\vec{N}$ terimi $P \in S \subseteq \mathrm{SN}$ terimine uygulanınca $x\,\vec{N}\,P \in T$ olur. $P[x := N]\,\vec{N} \in S \to T$ ise, $Q \in S$ için $P[x := N]\,\vec{N}\,Q$ terimi $T$ içindedir, yani $(\lambda x.P)\,N\,\vec{N}\,Q \in T$ olur. Her koşul boş olmayan kesişimlere geçer. @lem:girsn-abstraction için, her $N \in S$ için $P[x := N] \in T$ ise $N \in \mathrm{SN}$ olduğundan, $k = 0$ ile üçüncü koşul gereğince $(\lambda x.P)\,N \in T$ olur. Bu üç olgu @prop:girsn-arrow, @prop:girsn-forall ve @lem:girsn-abstraction yerine konunca ve $\mathcal{C}$ yerine doymuş kümelerin kümesi alınınca, @thm:girsn-adequacy ve @thm:girsn-girard değişmeden geçer. Her $R$ adayı doymuştur. $x\,\vec{N}$ terimi nötrdür ve indirgenmiş terimleri aynı biçimdedir, bu yüzden CR3 ve $\sum \nu(N_i)$ üzerinde tümevarımla $R$ içindedir. $P[x := N]\,\vec{N} \in R$ ve $N \in \mathrm{SN}$ olan $(\lambda x.P)\,N\,\vec{N}$ için CR3 ve $\nu(P[x := N]\,\vec{N}) + \nu(N)$ üzerinde tümevarım kullanın. Baş adım $R$ içinde bir terim verir ve her diğer adım, baş indirgenmiş terimi CR2 gereğince $R$ içinde olan ve ölçüsü daha küçük olan aynı biçimde bir terim verir. Karşıtı doğru değildir: $\lambda a.(\lambda b.b)\,a$ terimini içeren en küçük doymuş küme, onun indirgenmiş terimi $\lambda a.a$ terimini içermez, bu yüzden aday değildir.
:::

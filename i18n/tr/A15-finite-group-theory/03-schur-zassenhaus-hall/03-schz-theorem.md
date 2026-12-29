---
title: Schur-Zassenhaus teoremi
source: content/A15-finite-group-theory/03-schur-zassenhaus-hall/03-schz-theorem.md
source_hash: "9ff24207"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi $N$'nin değişmeli olması gerekmez. $|N|$ ile $|G : N|$'nin aralarında asal olduğunu varsaymayı sürdürüyoruz. Bir tümleyene giden yol daha küçük gruplardan geçer. Daha küçük bir grupta problem tümevarımla çözülür ve sonunda geriye yalnızca değişmeli bir $N$, yani önceki kısmın durumu kalır.

## Varlık

::: theorem thm:schz-existence (Schur-Zassenhaus, varlık) {lean="none: Mathlib has it as Subgroup.exists_right_complement'_of_coprime, and the tie is not made yet"}
$N$, sonlu bir $G$ grubunun normal bir alt grubu olsun ve $|N|$ ile $|G : N|$ aralarında asal olsun. O zaman $N$'nin $G$'de bir tümleyeni vardır.
:::

::: proof
$m = |G : N|$ alın. @lem:schz-coprime-index gereğince $G$'nin mertebesi $m$ olan bir alt grubunu bulmalıyız. $|G|$ üzerinde tümevarım kullanıyoruz. $N = 1$ ise $G$ böyle bir alt gruptur. Bu yüzden $N \ne 1$ olsun. Plan, $N$'nin Sylow alt gruplarına bakmaktır. Bunlardan biri $G$'de normal değilse onun normalleyenine geçeriz. Hepsi normalse birinin merkezine böleriz.

*Durum 1: $N$'nin, $G$'de normal olmayan bir $P$ Sylow alt grubu vardır.* $M = N_G(P)$ olsun; yani $M \ne G$'dir. Frattini argümanı, @prop:syl-frattini, $G = NM$ verir. $N \cap M$ grubu $M$'de normaldir ve
$$
M/(N \cap M) \cong NM/N = G/N .
$$
Demek ki $N \cap M$'nin $M$'deki indeksi $m$'dir ve mertebesi $|N|$'yi böler. Tümevarımla $M$'nin mertebesi $m$ olan bir alt grubu vardır.

*Durum 2: $N$'nin bütün Sylow alt grupları $G$'de normaldir.* $P \ne 1$ bunlardan biri ve $Z = Z(P)$ olsun. @prop:act-p-group-center gereğince $Z \ne 1$'dir. Merkez $P$'de karakteristiktir, dolayısıyla @lem:prim-characteristic gereğince $Z$, $G$'de normaldir. $G/Z$ grubunun, indeksi $m$ olan $N/Z$ normal alt grubu vardır ve bunun mertebesi $|N|$'yi böler. Tümevarımla $G/Z$'nin mertebesi $m$ olan bir $K/Z$ alt grubu vardır. Şimdi $Z$, $K$'nin indeksi $m$ olan değişmeli bir normal alt grubudur ve $|Z|$ ile $m$ aralarında asaldır. @thm:schz-abelian gereğince $Z$'nin $K$'de bir tümleyeni vardır ve bunun mertebesi $m$'dir.
:::

İspat kısadır, çünkü normal olmayan her şeyi atmak için Frattini argümanını kullanır. @fig:schz-induction ispatın iki adımını gösterir.

::: figure fig:schz-induction {fig=a15-schz-induction width=0.95}
İspatın iki adımı. Bir çizgi, bir alt grubu daha büyük bir alt grupla birleştirir. Sol: $M = N_G(P)$, $G$'den küçüktür ve mertebesi $m$ olan alt grup $M$'de bulunur. Sağ: önce $G/Z$'de $K/Z$, sonra $K$'de $H$ bulunur. Kalın çizgilerin indeksi $m$'dir.
:::

## Eşleniklik

İki tümleyen her zaman eşlenik midir? Değişmeli bir $N$ için öyledir. Sonraki ispat, $N$ çözülebilirse soruyu bu duruma indirger. $G/N$ çözülebilirse ortalama alma yerine Sylow teoremini kullanır.

::: theorem thm:schz-conjugacy (Schur-Zassenhaus, eşleniklik) {lean="none: Mathlib has the existence of a complement and not the conjugacy"}
$N$, sonlu bir $G$ grubunun normal bir alt grubu olsun ve $|N|$ ile $|G : N|$ aralarında asal olsun. $N$'nin ya da $G/N$'nin çözülebilir olduğunu varsayın. $H$ ve $K$, $N$'nin $G$'deki tümleyenleri ise bir $n \in N$ için $K = nHn^{-1}$ olur.
:::

::: proof
$K = gHg^{-1}$ olan bir $g \in G$ bulmak yeter. Çünkü o zaman $n \in N$ ve $h \in H$ olmak üzere $g = nh$ ve $gHg^{-1} = nHn^{-1}$ olur.

*Durum 1: $N$ çözülebilirdir.* $|N|$ üzerinde tümevarım kullanıyoruz. $N$ değişmeliyse @thm:schz-abelian teoremini uygularız. Değilse $N'$, $N$'nin [[commutator-subgroup|komütatör alt grubu]] olsun. $N'$, $N$'de karakteristiktir, dolayısıyla $G$'de normaldir ve $N$ çözülebilir olduğundan $1 \ne N' \ne N$ olur. $HN'/N'$ ve $KN'/N'$ gruplarının mertebesi $|G : N|$'dir. Demek ki bunlar, değişmeli $N/N'$ grubunun $G/N'$'deki tümleyenleridir. @thm:schz-abelian gereğince $gHg^{-1}N' = KN'$ olan bir $g \in G$ vardır. $KN'$ grubunda $N'$ normal alt grubunun $gHg^{-1}$ ve $K$ tümleyenleri vardır. Tümevarımla bunlar $KN'$ içinde eşleniktir.

*Durum 2: $G/N$ çözülebilirdir.* $|G|$ üzerinde tümevarım kullanıyoruz. $G = N$ ise $H = K = 1$ olur. Değilse $L/N$, $G/N$'nin bir [[minimal-normal-subgroup|minimal normal alt grubu]] olsun. @thm:prim-minimal-normal gereğince bu grup, birbirine izomorf basit grupların bir çarpımıdır. Bu basit gruplar çözülebilirdir, dolayısıyla @lem:solv-simple gereğince mertebeleri asaldır. Demek ki $L/N$, bir $p$ asalı için bir $p$-grubudur ve $p$, $|N|$'yi bölmez.

@lem:schz-dedekind gereğince $L = N(L \cap H)$ olur. Demek ki $L \cap H \cong L/N$, $L$'nin bir Sylow $p$-alt grubudur. Aynı biçimde $L \cap K$ de öyledir. Sylow teoremi gereğince bunlar $L$'de eşleniktir. $H$'yi, yine bir tümleyen olan bir eşleniğiyle değiştiririz ve $L \cap H = L \cap K$ olduğunu varsayabiliriz. Bu gruba $D$ deyin. $D$, 1 değildir. $L$, $G$'de normal olduğundan $D$ grubu $H$'de ve $K$'de normaldir. Demek ki $H$ ve $K$, $J = N_G(D)$'nin içindedir.

$N_1 = N \cap J$ alın. $H \le J$ olduğundan @lem:schz-dedekind $J = N_1H$ ve ayrıca $J = N_1K$ verir. $J/D$ grubunda $N_1D/D$ normal alt grubunu ele alın. $N \cap D = 1$ olduğundan mertebesi $|N_1|$'dir. $H/D$ ve $K/D$ gruplarının mertebesi $|G : N|/|D|$'dir ve bu, $N_1D/D$'nin $J/D$'deki indeksidir. Demek ki ikisi de onun tümleyenidir. $J/D$'nin $N_1D/D$ ile bölüm grubu $H/D$'ye izomorftur ve $H \cong G/N$ çözülebilir olduğundan çözülebilirdir. Tümevarımla $H/D$ ile $K/D$, $J/D$'de eşleniktir. Hem $H$ hem $K$, $D$'yi içerir, dolayısıyla $H$ ile $K$, $J$'de eşleniktir.
:::

İki teoreme birlikte **Schur-Zassenhaus teoremi** denir.

@thm:schz-conjugacy teoremindeki çözülebilirlik varsayımı her zaman sağlanır, ama bunun nedeni, ispatı 250 sayfadan uzun olan bir teoremdir. $|N|$ ve $|G : N|$ sayıları aralarında asaldır, dolayısıyla ikisinden biri tek sayıdır. Feit ve Thompson'ın tek mertebeli gruplar teoremi gereğince mertebesi tek sayı olan her grup çözülebilirdir [@feitthompson1963]. A3 bu teoremi @thm:solv-feit-thompson olarak ifade eder ve biz onu bu kitapta ispatlamıyoruz. Bu yüzden, onu gerektiren her ifadede “$N$ ya da $G/N$ çözülebilirdir” varsayımını tutuyoruz. Varlık için bu varsayım gerekmez.

Mertebelerin aralarında asal olması gereklidir. $\mathbb{Z}/4$'te mertebesi 2 olan alt grubun tümleyeni yoktur. $\mathbb{Z}/2 \times \mathbb{Z}/2$'de birinci çarpanın iki tümleyeni vardır ve bunlar eşlenik değildir.

## Bir tümleyenin içindeki alt gruplar

İkinci Sylow teoremi, Sylow alt gruplarının eşlenik olduğundan fazlasını söyler. Her $p$-alt grubunun bunlardan birinin içinde olduğunu da söyler. Aynısı burada da geçerlidir.

::: corollary cor:schz-into-complement (Küçük alt gruplar tümleyenlerin içindedir) {lean="none: not in Mathlib"}
$N$, sonlu bir $G$ grubunun, $|N|$ ile $|G : N|$ aralarında asal olan bir normal alt grubu ve $H$, $N$'nin bir tümleyeni olsun. $U \le G$, $|U|$ ile $|N|$ aralarında asal olan bir alt grup olsun ve $N$ ya da $U$ çözülebilir olsun. O zaman bir $n \in N$ için $U \le nHn^{-1}$ olur.
:::

::: proof
$NU$, $N$'yi içerdiğinden @lem:schz-dedekind $NU = N(H \cap NU)$ verir. Demek ki hem $H \cap NU$ hem de $U$, $N$'nin $NU$'daki tümleyenidir. $NU/N$ bölüm grubu $U$'ya izomorftur. @thm:schz-conjugacy gereğince $U = n(H \cap NU)n^{-1} \le nHn^{-1}$ olan bir $n \in N$ vardır.
:::

::: example ex:schz-order-odd (Mertebesi 1001 olan bütün gruplar)
$|G| = 1001 = 7 \cdot 11 \cdot 13$ olsun. Sylow 13-alt gruplarının sayısı 77'yi böler ve 13 modülünde 1'dir, dolayısıyla 1'dir. Demek ki mertebesi 13 olan bir $N$ normal alt grubu vardır. @thm:schz-existence gereğince bunun mertebesi 77 olan bir $H$ tümleyeni vardır. $N$'nin bir otomorfizmasının mertebesi 12'yi böler ve bu, 77 ile aralarında asaldır. Demek ki $H$, $N$'yi merkezler ve $G = N \times H$ olur. Aynı biçimde $H$ devirlidir: mertebesi 11 olan Sylow alt grubu $H$'de normaldir, çünkü 7, 11 modülünde 1 değildir; 7 de 10'u bölmez. Demek ki $G \cong \mathbb{Z}/1001$ olur.
:::

::: check chk:schz-theorem
1. @thm:schz-existence teoreminin ispatı, $|N|$ ile $|G : N|$'nin aralarında asal olduğunu nerede kullanır?
2. $N \trianglelefteq G$, $|N| = 9$ ve $|G : N| = 4$ olsun. $G$'nin mertebesi 4 olan kaç alt grubu olabilir?
3. $N \trianglelefteq G$ olsun, $|N|$ ile $|G : N|$ aralarında asal olsun ve $H$ bir tümleyen olsun. $H$'nin eşleniği olan tümleyenlerin sayısının $|N : C_N(H)|$ olduğunu gösterin.
:::

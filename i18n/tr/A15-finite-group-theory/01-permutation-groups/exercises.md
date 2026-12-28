---
title: Alıştırmalar
source: content/A15-finite-group-theory/01-permutation-groups/exercises.md
source_hash: "3d00c57e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:prim-cyclic-twelve {level=1}
$\mathbb{Z}/12$ devirli grubu kendi üzerinde toplamayla etki eder. Bütün blok sistemlerini bulun. Bunların kaçı aşikâr değildir? $0$, $3$ ve $9$'u içeren en küçük blok hangisidir, $0$, $4$ ve $6$'yı içeren en küçük blok hangisidir?
:::

::: exercise exr:prim-abelian-regular {level=1}
$G \le \operatorname{Sym}(X)$ geçişli ve değişmeli olsun. $G$'nin düzenli olduğunu gösterin. $S_4$'ün, mertebesi 4 olan ve düzenli olmayan değişmeli bir alt grubunu bulun ve hangi koşulun sağlanmadığını söyleyin.
:::

::: exercise exr:prim-rank-pairs {level=1}
$n \ge 4$ olan $S_n$, iki noktalı $\binom n2$ küme üzerinde etki etsin. Alt yörüngeleri, bunların büyüklüklerini ve rankı bulun. Etki hangi $n$'ler için ilkeldir?
:::

::: exercise exr:prim-pairings {level=1}
$\{1, 2, 3, 4\}$'ü iki çifte ayırmanın üç yolu vardır. $S_4$'ün bu üç eşleştirme üzerindeki etkisini betimleyin: çekirdeğini, görüntüsünü ve bir noktanın sabitleyenini bulun. Etki ilkel midir? $S_4$'ün hangi maksimal alt grubunu elde edersiniz?
:::

::: exercise exr:prim-regular-centralizer {level=2}
$R$, $\operatorname{Sym}(X)$'in düzenli bir alt grubu ve $C$, onun $\operatorname{Sym}(X)$ içindeki merkezleyeni olsun. $C$'nin düzenli olduğunu, $R$'nin $C$'nin merkezleyeni olduğunu ve ancak ve ancak $R$ değişmeli ise $C = R$ olduğunu gösterin.
:::

::: exercise exr:prim-two-cosets {level=2}
$G$, $|X| \ge 2$ olan $X$ üzerinde geçişli olarak etki etsin, $x \in X$ olsun ve $g \in G$, $x$'i sabit bırakmayan herhangi bir eleman olsun. Etkinin ancak ve ancak $G = G_x \cup G_x g G_x$ ise 2 kat geçişli olduğunu gösterin.
:::

::: exercise exr:prim-derived {level=2}
$G$, değişmeli olmayan ilkel bir permütasyon grubu olsun. $G'$ komütatör alt grubunun geçişli olduğunu gösterin. “Değişmeli olmayan” koşulunun gerekli olduğunu gösterin. Buradan, değişmeli olmayan çözülebilir ilkel bir grubun, $N \le G'$ olan ve mertebesi grubun derecesine eşit olan bir $N \ne 1$ normal alt grubu olduğu sonucunu çıkarın.
:::

::: exercise exr:prim-wreath-maximal {level=2}
$m, k \ge 2$ olsun ve $mk$ noktalı bir $X$ kümesini, her birinde $m$ nokta olan $k$ parçaya ayırın. $W$, $X$'in, parçaları permüte eden bütün permütasyonlarının grubu olsun. Noktaların adları farkıyla bu grup $S_m \wr S_k$'dir. $W$'nin aşikâr olmayan bloklarının yalnızca bu parçalar olduğunu ve $W$'nin $S_{mk}$'nin maksimal bir alt grubu olduğunu gösterin.
:::

::: exercise exr:prim-agl-two {level=2}
$n \ge 2$ olmak üzere $V = \mathbb{F}_2^n$ olsun. $\mathrm{AGL}(V)$'nin $2^n$ vektör üzerinde 3 kat geçişli olduğunu gösterin. Hangi $n$'ler için 4 kat geçişlidir?
:::

::: exercise exr:prim-s5-in-s6 {level=2}
$S_5$ grubu, Sylow 5-alt grupları üzerinde eşlemeyle etki eder.

1. Bunlardan altı tane olduğunu ve etkinin sadık ve geçişli olduğunu gösterin. Demek ki $S_6$'nın, $S_5$'e izomorf olan geçişli bir alt grubu vardır.
2. $S_5$'in bir transpozisyonunun altı alt grup üzerindeki devir tipi nedir?
3. $M$, $S_6$'nın mertebesi 120 olan herhangi bir alt grubu olsun, örneğin $\mathrm{PGL}_2(5)$. $S_6$'yı $M$'nin altı yan kümesi üzerinde etki ettirin ve $M \cong S_5$ sonucunu çıkarın.
:::

::: exercise exr:prim-suborbit-two {level=2}
$G$, derecesi $n$ olan ve büyüklüğü 2 olan bir alt yörüngesi olan ilkel bir permütasyon grubu olsun. $n$'nin tek sayı olan bir asal olduğunu ve $G$'nin mertebesi $2n$ olan dihedral bir grup olduğunu gösterin. $G_x$'in bu alt yörüngesinden bir $y$ seçin ve önce $G_x \cap G_y$'nin hem $G_x$'te hem $G_y$'de normal olduğunu gösterin.
:::

::: exercise exr:prim-rank-bound {level=2}
$G$, derecesi $n$, rankı $r$ olan ve büyüklüğü $d > 1$ olan bir alt yörüngesi olan ilkel bir permütasyon grubu olsun. Şunu gösterin:
$$
n \le 1 + d + d^2 + \dots + d^{r - 1} .
$$
On çift üzerindeki $S_5$ için ve yedi nokta üzerindeki $D_7$ için iki tarafı karşılaştırın.
:::

::: exercise exr:prim-cycle-n-1 {level=2}
Derecesi $n \ge 3$ olan ilkel bir grup, uzunluğu $n - 1$ olan bir devir içeriyor. Grubun 2 kat geçişli olduğunu gösterin. Derecesi 8 olan ilkel bir gruptaki bir 7-devrin, grubu $A_8$'i içermeye zorlamadığını gösterin ve bunun neden @thm:prim-jordan-prime ile çelişmediğini söyleyin.
:::

::: exercise exr:prim-bochert {level=3}
$G \le \operatorname{Sym}(X)$ ilkel ve derecesi $n$ olsun; $G$'nin, çift permütasyonların grubu olan $\operatorname{Alt}(X)$'i içermediğini varsayın. $Y$, $G_{(Y)} = 1$ olan ve nokta sayısı olabildiğince az olan bir küme olsun.

1. $s$ ve $t$, ikisinin de yerinden oynattığı tam olarak bir nokta olan permütasyonlar olsun. $sts^{-1}t^{-1}$'in bir 3-devir olduğunu gösterin.
2. $|Y| \le n/2$ olduğunu gösterin. Bu yanlışsa $G$'nin, yalnızca $Y$'nin noktalarını yerinden oynatan bir $s \ne 1$ elemanını ve bunlardan yalnızca birini yerinden oynatan bir $t$ elemanını bulun.
3. $|\operatorname{Sym}(X) : G| \ge \lfloor (n + 1)/2 \rfloor!$ sonucunu çıkarın.
:::

::: exercise exr:prim-sharply-four {level=3}
$G$, derecesi $n$ olan kesin 4 kat geçişli bir permütasyon grubu olsun. $n = 5$ için $G = S_5$ ve $n = 6$ için $G = A_6$ olduğunu gösterin. $n = 7$ için böyle bir grup olmadığını gösterin. Aynı akıl yürütme, derecesi 7 olan 4 kat geçişli bir grup hakkında genel olarak ne söyler?
:::

::: exercise exr:prim-two-transitive-normal {level=3}
$G$, derecesi $n \ge 2$ olan 2 kat geçişli bir permütasyon grubu olsun. $G$'nin yalnızca bir $N$ minimal normal alt grubu olduğunu gösterin. Ya $N$'nin elemanter değişmeli ve düzenli olduğunu ya da $C_G(N) = 1$ olduğunu gösterin. Şu sonucu çıkarın: $n$ bir asalın kuvveti değilse $G$, $\operatorname{Aut}(N)$'nin, $N$'nin bütün iç otomorfizmalarını içeren bir alt grubuna izomorftur. Derecesi 6 olan $S_6$ ve $\mathrm{PGL}_2(5)$ grupları için $N$'yi bulun.
:::

::: exercise exr:prim-random-pairs {level=4 source=dixon1969 compute=true}
12 noktanın iki permütasyonunu rastgele, düzgün dağılımla ve bağımsız olarak seçin. Bunların $S_{12}$'yi mi, $A_{12}$'yi mi, geçişli olmayan bir grubu mu, geçişli ama ilkel olmayan bir grubu mu, yoksa başka bir ilkel grubu mu ürettiğine karar veren bir program yazın. Programı çok sayıda ikili için çalıştırın ve beş olasılığı tahmin edin. Dev olmayan geçişli grupların mertebeleri hangileridir? Geçişli bir grubun olasılığını, bir noktanın yörüngesi üzerinden bir özyinelemeyle kesin olarak hesaplayın.
:::

::: exercise exr:prim-lean-two-transitive {level=2 lean=true}
$G$, en az iki noktalı bir $X$ kümesi üzerinde etki etsin; farklı noktalardan oluşan herhangi bir ikiliyi, yine farklı noktalardan oluşan herhangi bir ikiliye $G$'nin en az bir elemanı göndersin. Etkinin ilkel olduğunu Lean'de ispatlayın. Mathlib ilkel bir etkiye `MulAction.IsPreprimitive` der. Bir bloğun tanımını, `MulAction.isBlock_iff_smul_eq_of_mem`'i kullanın.
:::

## Konuşalım

- *Anlatın.* On iki oyun kartı alın ve $r$ ve $s$ karıştırmalarını yapın. Birinden iki kart ve iki yer söylemesini isteyin. Kartları @sec:prim-opening kısmındaki yöntemle oraya getirin ve bunun neden her zaman işe yaradığını açıklayın.
- Bir küpün köşelerini, ayrıtlarını ya da yüzlerini, küpün her dönmesi renkleri permüte edecek biçimde boyayın. Üç etkiden hangileri ilkeldir?
- @sec:prim-computing kısmındaki test, “evet” dediğinde bir ispat, “hayır” dediğinde bir olasılık verir. Başka nerede böyle bir cevabı kabul edersiniz ve olasılığın ne kadar küçük olması gerekir?
- Proje: Geçişli bir grubun bütün blok sistemlerini bulan bir program yazın. Onu $4, 6, 8, \dots, 24$ kartlık desteler için kusursuz karıştırmaların grupları üzerinde test edin ve gördüklerinizi betimleyin.

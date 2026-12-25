---
title: Kelimesiz serbest gruplar
source: content/F6-category-theory/07-adjoint-functor-theorems/04-aft-free-groups.md
source_hash: "5439b6dd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$U \colon \mathsf{Grp} \to \mathsf{Set}$ unutkan funktörünün bir sol eşleniği vardır: serbest grup. A3 onu indirgenmiş kelimelerden kurdu (A3, Bölüm 11). Bu kısım onu @thm:aft-general ile, hiç kelime kullanmadan kurar. Tek girdi, bir küme tarafından üretilen grubun büyüklüğü için bir sınırdır.

## Büyüklük için bir sınır

::: proposition prop:aft-size-bound (Üretilen alt grubun büyüklüğü)
$H$ bir grup olsun, $T \subseteq H$ olsun ve $\kappa = \max(|T|, \aleph_0)$ olsun. O zaman $\langle T \rangle$ alt grubunun en çok $\kappa$ elemanı vardır.
:::

::: proof
@prop:cos-words gereğince, $\langle T \rangle$ içindeki her eleman, $n \ge 0$, $t_i \in T$ ve $\epsilon_i = \pm 1$ olmak üzere $t_1^{\epsilon_1} \cdots t_n^{\epsilon_n}$ biçiminde bir çarpımdır. $A_n$, uzunluğu $n$ olan bu çarpımların kümesi olsun. Bu küme $(T \times \{1, -1\})^n$ kümesinin görüntüsüdür. @thm:crd-hessenberg gereğince $|T \times \{1, -1\}| \le \kappa \cdot \kappa = \kappa$ olur ve $n$ üzerinden tümevarımla $n \ge 1$ için $|A_n| \le \kappa^n = \kappa$ bulunur. Ayrıca $|A_0| = 1$. @thm:crd-union-bound gereğince $|\langle T \rangle| = |\bigcup_n A_n| \le \aleph_0 \cdot \kappa = \kappa$.
:::

::: lean prop:aft-size-bound
:::

Sınır iki yönden de keskindir. Sonlu ve boş olmayan bir küme üzerindeki serbest grup sayılabilir sonsuzdur, bu yüzden $\aleph_0$ gereklidir. $\kappa$ tane farklı elemanı olan bir $T$ kümesi en az $\kappa$ eleman verir, bu yüzden $|T|$ gereklidir.

## Genel teoremle serbest grup

Bir çözüm kümesi bir küme olmalıdır. En çok $\kappa$ büyüklüğündeki gruplar bir öz sınıf oluşturur ama her biri, elemanları $|M| = \kappa$ olan sabit bir $M$ kümesinde bulunan bir gruba izomorftur. Bir grup yapısını taşımak için $K$ bir grup olsun ve $\beta \colon K \to A$, bir $A$ kümesi üzerine bir birebir örten fonksiyon olsun. O zaman $a \cdot b = \beta(\beta^{-1}(a) \, \beta^{-1}(b))$ işlemi $A$'yı bir grup yapar ve $\beta$ bir izomorfizma olur.

::: proposition prop:aft-free-group (Serbest gruplar vardır)
$U \colon \mathsf{Grp} \to \mathsf{Set}$ unutkan funktörünün bir sol eşleniği vardır.
:::

::: proof
@prop:lim-grp-creates gereğince $\mathsf{Grp}$ kategorisi tamdır ve $U$ limitleri korur. $S$ bir küme olsun, $\kappa = \max(|S|, \aleph_0)$ olsun ve $M$, $|M| = \kappa$ olan bir küme olsun. $\Sigma$, alttaki kümesi $M$'nin bir alt kümesi olan bir $H$ grubu ile bir $f \colon S \to H$ fonksiyonundan oluşan $(H, f)$ ikililerinin kümesi olsun. $A \subseteq M$ üzerindeki bir grup yapısı bir $A \times A \to A$ fonksiyonudur, bu yüzden $\Sigma$ bir kümedir.

$g \colon S \to K$, bir $K$ grubuna giden bir fonksiyon olsun ve $K' = \langle g(S) \rangle$ olsun. @prop:aft-size-bound gereğince $|K'| \le \kappa$ olur, dolayısıyla $K'$ kümesinden $M$'nin bir $A$ alt kümesi üzerine bir $\beta$ birebir örten fonksiyonu vardır. $K'$ içindeki grup yapısını $A$'ya taşıyın, sonuç $H$ olsun ve $f = \beta \circ g$ olsun. O zaman $(H, f) \in \Sigma$ olur ve $g = \varphi \circ f$ olur; burada $\varphi$, $\beta^{-1}$ ile $K' \to K$ içerme homomorfizmasının bileşkesidir. Demek ki $\Sigma$, $S$ noktasında bir çözüm kümesidir ve @thm:aft-general bir sol eşlenik verir.
:::

::: lean prop:aft-free-group
:::

@thm:aft-general teoreminin ispatı burada açık hâle getirilebilir. $P = \prod_{(H, f) \in \Sigma} H$ olsun ve $p \colon S \to P$, bileşenleri $f$ olan fonksiyon olsun. $F = \langle p(S) \rangle \subseteq P$ olsun. Bir $g \colon S \to K$ fonksiyonu için, ispattaki gibi $(H, f)$ ve $\varphi$ seçin. O zaman $\varphi \circ \pi_{(H, f)}$ homomorfizmasının $F$'ye kısıtlaması, $p(s)$ elemanını $g(s)$ elemanına gönderen bir homomorfizmadır. $p(S)$ üzerinde aynı olan iki homomorfizma $F$ üzerinde de aynıdır. Böylece $(F, p)$, $S$'den $U$'ya bir evrensel oktur.

$p$ fonksiyonu birebirdir. $s \ne t$ için $\Sigma$ içinde, $H \cong \mathbb{Z}/2$, $f(s) = 1$ ve $f(t) = 0$ olan bir $(H, f)$ ikilisi vardır. O zaman $p(s)$ ve $p(t)$ elemanlarının $(H, f)$ indisindeki bileşenleri farklıdır.

İndirgenmiş kelimelerden oluşan $F(S)$ serbest grubu da $S$'den $U$'ya bir evrensel oktur (@thm:pres-universal). @thm:adj-unique gereğince, her $s$ harfini $p(s)$ elemanına gönderen izomorfizma ile $\langle p(S) \rangle$ grubuna izomorftur. İki inşa farklı şeyler gösterir. Kelimeler bir normal biçim verir ve kelime problemini çözer. Çarpım ise serbest bir grubun bir grup çarpımına gömüldüğünü ve $F(S)$ içindeki iki farklı elemanın, en çok $|S|$ eleman tarafından üretilen bir grupta farklı görüntülere sahip olduğunu gösterir.

@fig:aft-free-group içindeki resim çözüm kümesini sonlu bir durumda gösterir. İki elemanlı bir kümeden $S_3$'e $36$ fonksiyon vardır ve her biri, görüntüsünün ürettiği alt grup üzerinden çarpanlarına ayrılır.

::: figure fig:aft-free-group {fig=f6-aft-free-group width=0.95}
İki elemanlı bir kümeden $S_3$'e giden fonksiyonlar, ürettikleri alt gruba göre ayrılmış olarak. $S = \{a, b\}$ kümesinden bir $G$ grubuna giden bir $f$ fonksiyonu, $G$'nin $f(a)$ ve $f(b)$ tarafından üretilen alt grubu üzerinden çarpanlarına ayrılır. Sol: bu çarpanlara ayırma ve $\langle f(S) \rangle$ alt grubunun $G$ içine içerme homomorfizması. Sağ: $S_3$'ün alt grupları Hasse diyagramıyla gösterilmiştir; her birinin yanında, görüntüsü onu üreten $S \to S_3$ fonksiyonlarının sayısı yazılıdır. Bu sayılar, aşikâr grup için $1$, mertebesi $2$ olan üç alt grubun her biri için $3$, alterne grup $A_3$ için $8$ ve $S_3$'ün kendisi için $18$'dir. Program $36$ fonksiyonun hepsini gezer, her görüntünün ürettiği alt grubu hesaplar ve bu sayıları kontrol eder. Ayrıca, bir üreteç ikilisine giden $18$ fonksiyonun her birinin serbest gruptan tek bir homomorfizmaya genişlediğini, uzunluğu en çok $3$ olan indirgenmiş kelimelerin değerini hesaplayarak kontrol eder.
:::

## Diğer cebirler için aynı ispat

@prop:aft-free-group ispatı üç olguyu kullanır: kategori tamdır, unutkan funktör limitleri korur ve bir küme tarafından üretilen yapının büyüklüğü sınırlıdır. Aynı üç olgu başka birçok cebir için de geçerlidir.

::: proposition prop:aft-abelianization (Değişmelileştirme vardır)
$I \colon \mathsf{Ab} \to \mathsf{Grp}$ içerme funktörünün bir sol eşleniği vardır.
:::

::: proof
Değişmeli grupların çarpımı değişmelidir, değişmeli bir grubun alt grubu da öyledir. Bu yüzden değişmeli grupların $\mathsf{Grp}$ içindeki çarpımları ve eşitleyicileri $\mathsf{Ab}$ içinde bulunur ve $\mathsf{Ab}$ tam alt kategori olduğundan orada da çarpım ve eşitleyicidir. @thm:lim-products-equalizers gereğince $\mathsf{Ab}$ tamdır ve $I$ limitleri korur, çünkü limitler iki kategoride de çarpımlardan ve eşitleyicilerden aynı biçimde kurulur.

$G$ bir grup olsun. Değişmeli bir gruba giden bir $f \colon G \to A$ homomorfizması, görüntüsü $f(G)$ üzerinden çarpanlarına ayrılır; $f(G)$ en çok $|G|$ elemanlı değişmeli bir gruptur. Dolayısıyla alttaki kümesi $G$'nin bir alt kümesi olan bir $B$ değişmeli grubu ile bir $f \colon G \to B$ homomorfizmasından oluşan $(B, f)$ ikilileri, $G$ noktasında bir çözüm kümesi oluşturur. @thm:aft-general gereğince $I$'nın bir sol eşleniği vardır.
:::

::: lean prop:aft-abelianization
:::

@thm:adj-unique gereğince bu sol eşlenik, @prop:adj-abelianization içindeki $G \mapsto G^{\mathrm{ab}}$ funktörüdür. Aynı argüman [[free-abelian-group|serbest Abel grubunu]] ve bir $R$ halkası üzerindeki [[free-module|serbest modülü]] de verir: bir $T$ kümesi tarafından üretilen bir alt modülün en çok $\max(|T|, |R|, \aleph_0)$ elemanı vardır. Ayrıca serbest halkayı ve serbest monoidi, elemanlarını betimlemeden verir. Her durumda @thm:aft-general varlığı ispatlar, bir normal biçim bulmak için ise ayrı bir argüman gerekir.

@sec:aft-question kısmındaki cebirler bunun dışındadır. Tam Boole cebirlerinin sonsuz işlemleri vardır ve sayılabilir bir küme tarafından üretilen tam alt cebirin büyüklüğü için, @thm:aft-gaifman-hales gereğince, bir sınır yoktur. Bu yüzden çözüm kümesi yoktur ve $\mathbb{N}$ üzerinde serbest bir tam Boole cebiri yoktur.

## Sonlu gruplarda çözüm kümeleri

Sonlu bir $G$ grubu ve bir $\{1, \dots, k\}$ kümesi için `aft` paketi, bütün $f \colon \{1, \dots, k\} \to G$ fonksiyonları için $\langle f(1), \dots, f(k) \rangle$ alt gruplarını listeler. Bu alt gruplar ve onlara giden fonksiyonlar, $\{1, \dots, k\}$ kümesinden $G$'ye giden fonksiyonlar için bir çözüm kümesi oluşturur.

::: algorithm alg:aft-solution-set (Sonlu bir kümeden sonlu bir gruba giden fonksiyonların çözüm kümesi)
1. her $f \colon \{1, \dots, k\} \to G$ fonksiyonu için, kilometre sayacı sırasıyla:
2. | $H = \langle f(1), \dots, f(k) \rangle$ alt grubunu, $\{e\}$ kümesinin her $f(i)$ ile soldan çarpma altındaki kapanışı olarak hesaplayın
3. | $H$ listedeyse sayacına $1$ ekleyin; değilse $H$'yi listeye sayaç $1$ ile ekleyin
:::

::: lean alg:aft-solution-set
:::

Sonlu bir grupta, çarpımlar altında kapalı boş olmayan bir alt küme bir alt gruptur, çünkü $g^{-1}$, $g$'nin bir kuvvetidir. Bu yüzden adım 2, $\langle f(1), \dots, f(k) \rangle$ alt grubunu hesaplar. $|G|^k$ fonksiyon vardır ve adım 2 her biri için $O(k \, |G|)$ çarpım alır, bu yüzden algoritma $O(k \, |G|^{k+1})$ çarpım alır. Döngü şöyledir.

```go file=examples/F6/aft/aft.go region=solution
for {
    gens := make([]perm.Perm, k)
    for i, j := range f {
        gens[i] = G.Elems[j]
    }
    h := Generated(n, gens)
    key := ""
    for _, s := range h {
        key += s + ";"
    }
    if i, ok := index[key]; ok {
        count[i]++
    } else {
        index[key] = len(subgroups)
        subgroups = append(subgroups, h)
        count = append(count, 1)
    }
    i := 0 // the next map, in the order of an odometer
    for i < k && f[i] == len(G.Elems)-1 {
        f[i] = 0
        i++
    }
    if i == k {
        break
    }
    f[i]++
}
```

Testler @fig:aft-solution-set ve @fig:aft-free-group içindeki sayıları kontrol eder. $G = S_3$ ve $k = 1$ için mertebeleri $1, 2, 2, 2, 3$ olan $5$ alt grup vardır. $k = 2$ için sayıları $1, 3, 3, 3, 8, 18$ olan $6$ alt grup vardır. $G = S_4$ ve $k = 2$ için $576$ fonksiyon, mertebeleri $24$'ü bölen alt gruplar üretir ve bazıları $S_4$'ün tamamını üretir.

::: check chk:aft-free-groups
1. $T$, bir grubun sayılabilir bir alt kümesi olsun. $\langle T \rangle$ en çok ne kadar büyük olabilir?
2. @prop:aft-free-group ispatında $\Sigma$ neden, $|H| \le \kappa$ olan bütün $(H, f)$ ikililerinin sınıfı olamaz?
3. $\{a, b\} \to \mathbb{Z}/2 \times \mathbb{Z}/2$ fonksiyonlarından kaç tanesinin görüntüsü bütün grubu üretir?
:::

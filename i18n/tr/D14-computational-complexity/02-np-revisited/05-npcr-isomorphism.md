---
title: Bütün NP-tam kümeler aynı küme midir?
source: content/D14-computational-complexity/02-np-revisited/05-npcr-isomorphism.md
source_hash: "58df9f2f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Formüller ve çizgeler farklı görünür. Ama $\mathrm{SAT}$'tan $\mathrm{CLIQUE}$'e ve geriye giden indirgemeler, bir taraftaki her soruyu öbür taraftaki bir soruya çevirir. $\mathrm{CLIQUE}$, kelimelerine başka adlar verilmiş $\mathrm{SAT}$ bile olabilir mi?

::: definition def:npcr-isomorphic (İzomorf kümeler) {lean="none: not in Mathlib"}
$A, B \subseteq \{0, 1\}^*$ iki küme olsun. $x \in A$ ancak ve ancak $h(x) \in B$ ise sağlanacak ve hem $h$ hem de $h^{-1}$ polinom zamanda hesaplanabilecek şekilde bir $h : \{0, 1\}^* \to \{0, 1\}^*$ birebir örten fonksiyonu varsa, bu iki kümeye [[polynomially-isomorphic-sets|**polinom zamanda izomorf**]] (isomorphic in polynomial time) denir.
:::

Zıt yönlerdeki iki birebir fonksiyon, Schröder-Bernstein teoremi (@thm:schroeder-bernstein) gereğince birebir örten bir fonksiyon verir. L. Berman ve J. Hartmanis bunu 1977'de kullandı [@bermanhartmanis1977]. İki indirgemeyi birebir yaptılar ve onları o teoremdeki gibi birleştirdiler. Birebir örten fonksiyonun hesaplanması özen ister, çünkü F1'deki ispat sonsuz olabilen bir zinciri izler.

## Geri alınabilen dolgu

Bir indirgeme birçok kelimeyi tek bir kelimeye götürebilir. Bunu, $x$ kelimesinin kendisini sonucun içine, yeniden bulunabileceği bir yere yazarak düzeltiriz.

::: definition def:npcr-paddable (Doldurulabilir küme) {lean="none: not in Mathlib"}
Bir $A$ kümesi için, her ikisi de polinom zamanda hesaplanabilen $\mathrm{pad} : \{0, 1\}^* \times \{0, 1\}^* \to \{0, 1\}^*$ ve $\mathrm{dec} : \{0, 1\}^* \to \{0, 1\}^*$ fonksiyonları varsa ve bunlar bütün $x$ ve $y$ kelimeleri için aşağıdaki özellikleri sağlıyorsa, $A$'ya [[paddable-set|**doldurulabilir küme**]] (paddable set) denir:

1. $\mathrm{pad}(x, y) \in A$ ancak ve ancak $x \in A$ ise sağlanır;
2. $|\mathrm{pad}(x, y)| > |x| + |y|$;
3. $\mathrm{dec}(\mathrm{pad}(x, y)) = y$.
:::

::: proposition prop:npcr-sat-paddable (Bilinen problemler doldurulabilirdir) {lean="none: tested in the program"}
$\mathrm{SAT}$, $\mathrm{3SAT}$ ve $\mathrm{CLIQUE}$ doldurulabilir kümelerdir.
:::

::: proof
Bir listenin kodu, parçalarının kodlarının toplamından daha uzundur. Bu yüzden yalnızca ekleme yaparsak Özellik 2 sağlanır. Kod olmayan bir $x$ kelimesi kümede değildir. Onun yerine, $x$'ten daha uzun olan ve hayır cevabını veren bir nesne koyarız.

*$\mathrm{SAT}$.* $x$, bir $\varphi$ formülünün kodu olsun. Numaraları $\varphi$ içindeki bütün numaralardan büyük olan yeni $u, v_1, \dots, v_{|y|}$ değişkenlerini alın. $\varphi$'nin arkasına $(u)$ tümcesini iki kez yazın. Bu bir işaretleyicidir. Sonra $y$'nin her harfi için, $y_i = 1$ ise $(v_i)$ tümcesini, $y_i = 0$ ise $(\neg v_i)$ tümcesini yazın. Yeni tümcelerin $\varphi$ ile ortak değişkeni yoktur ve bu tümceler sağlanabilir. Bu yüzden yeni formül ancak ve ancak $\varphi$ sağlanabilir ise sağlanabilirdir. Kodu çözmek için, bir kopyası öbürünün hemen arkasında olacak şekilde iki kez yazılmış son tümceyi arayın. İşaretleyicinin arkasındaki tümcelerin hepsi birbirinden farklıdır, bu yüzden bu arama işaretleyiciyi bulur ve onun arkasındaki işaretler $y$'dir. İşaretleyici yoksa $\mathrm{dec}$ boş kelimeyi versin. $x$ bir kod değilse, $\varphi$'nin yerine $|x| + 2$ tümceli $(x_1) \wedge (\neg x_1) \wedge (x_1) \wedge \dots$ formülünü kullanın.

*$\mathrm{3SAT}$.* Her yeni tümce için üç yeni değişken kullanın. İşaretleyici, iki kez yazılan bir $(u \vee u' \vee u'')$ tümcesidir. Bir $1$ harfi üç pozitif literalli bir tümce, bir $0$ harfi ise üç olumsuz literalli bir tümce olur. Kod olmayan bir $x$ kelimesinin yerine, üç değişken üzerindeki sekiz tümceyi bu sırayla $|x| + 1$ kez tekrarlanmış olarak alın.

*$\mathrm{CLIQUE}$.* Yeni bir ayrıt iki köşeli bir kliktir, bu yüzden küçük $k$ değerleri özen ister. Önce birbirine ve bütün eski köşelere bağlı üç köşe ekleyin ve $k$'nin yerine $k + 3$ koyun. Sonra $y$'nin bir kodunun her harfi için bir köşe çifti ekleyin: $1$ için ayrıtlı, $0$ için ayrıtsız. $k + 3$ köşeli bir klik, böyle bir çiftin hiçbir köşesini içermez. @exr:npcr-graph-padding ayrıntıları verir ve Hamilton yollarını da ele alır.
:::

::: example ex:npcr-pad (Bir formülü doldurmak)
$\varphi = (x_1 \vee \neg x_2) \wedge (x_2)$ ve $y = 101$ için yeni formül $\varphi \wedge (x_3) \wedge (x_3) \wedge (x_4) \wedge (\neg x_5) \wedge (x_6)$ olur. İki kez yazılmış son tümce $(x_3)$'tür ve onun arkasında $1, 0, 1$ işaretlerini okuruz. $\varphi$'nin kendisi iki kez yazılmış bir tümceyle bitiyorsa hiçbir şey ters gitmez, çünkü işaretleyici daha sonra gelir.
:::

Programda negatif bir sayı, olumsuzu alınmış bir değişkendir. `Unpad` fonksiyonu kodu çözer: işaretleyiciyi sondan başlayarak arar ve onun arkasındaki işaretleri okur.

```go file=examples/D14/npsets/pad.go region=pad
// Pad appends the word y to the formula f. The marker is a clause with one new variable, written
// twice. Then comes one clause with a new variable for each letter: v for 1, and -v for 0.
func Pad(f CNF, y []int) CNF {
    g := CNF{f.Vars + 1 + len(y), slices.Clone(f.Clauses)}
    mark := f.Vars + 1
    g.clause(mark)
    g.clause(mark)
    for i, a := range y {
        g.clause((2*a - 1) * (mark + 1 + i))
    }
    return g
}
```

## Berman ve Hartmanis teoremi

::: theorem thm:npcr-berman-hartmanis (Berman ve Hartmanis) {lean="none: not in Mathlib"}
$A$ ve $B$, $A \le_p B$ ve $B \le_p A$ olan doldurulabilir kümeler olsun. O zaman $A$ ve $B$ polinom zamanda izomorftur. Özel olarak, bütün doldurulabilir NP-tam kümeler polinom zamanda izomorftur.
:::

::: proof
*İyi indirgemeler.* $f_0$, $A$'dan $B$'ye bir indirgeme olsun. $f(x) = \mathrm{pad}_B(f_0(x), x)$ tanımlayalım. Bu, Özellik 1 gereğince $A$'dan $B$'ye bir indirgemedir ve Özellik 2 gereğince $|f(x)| > |x|$ olur. Birebirdir, çünkü $\mathrm{dec}_B(f(x)) = x$. Tersi de hesaplanabilir: $z$ verildiğinde $x = \mathrm{dec}_B(z)$ kelimesini hesaplayın ve $f(x) = z$ olup olmadığını kontrol edin. Değilse $z$, $f$'nin bir değeri değildir. Aynı yolla $B$'den $A$'ya bu özellikleri taşıyan bir $g$ indirgemesi elde ederiz.

*Zincirler.* $\{0, 1\}^*$ kümesinin iki kopyasını alın: soldaki $A$ için, sağdaki $B$ için. Soldaki bir $x$ kelimesinden olabildiğince geriye gidin: $g^{-1}(x)$'e, sonra $f^{-1}(g^{-1}(x))$'e ve böyle devam edin. Geriye doğru her adım kelimeyi kısaltır, çünkü $f$ ve $g$ kelimeleri uzatır. Bu yüzden zincir en çok $|x|$ adım sonra durur. Son kelime $g$'nin bir değeri değilse solda, son kelime $f$'nin bir değeri değilse sağda durur. @thm:schroeder-bernstein için verilen genel ispatta zincir sonsuz olabilir. Şimdi zincir solda duruyorsa $h(x) = f(x)$, sağda duruyorsa $h(x) = g^{-1}(x)$ olsun. @fig:npcr-zigzag bazı zincirleri gösterir. İkinci durumda $x$, $g$'nin bir değeridir, çünkü aksi hâlde zincir solda $x$'te durur.

*$h$ birebir örtendir.* $z$ sağda bir kelime olsun ve $z$'den geriye gidin. Zinciri solda duruyorsa, en az bir $x$ için $z = f(x)$ olur ve $x$'in zinciri de orada durur, dolayısıyla $h(x) = z$. Sağda duruyorsa $x = g(z)$ olsun. $x$'in zinciri $z$'den geçer, dolayısıyla $h(x) = z$. Demek ki $h$ örtendir ve bu kural $h^{-1}$'i hesaplar. $h(x) = h(x') = z$ ise $x$, $z$ ve $x'$ kelimelerinin zincirleri aynı tarafta durur. Bu yüzden hem $x$ hem de $x'$ aynı kuralla bulunmuştur ve $f$ ile $g$ birebir olduğu için $x = x'$ olur.

*$h$ bir indirgemedir.* $h(x) = f(x)$ ise, $f$ bir indirgeme olduğu için $x \in A$ ancak ve ancak $h(x) \in B$ ise sağlanır. $h(x) = g^{-1}(x)$ ise $z = h(x)$ olsun. O zaman $z \in B$ ancak ve ancak $g(z) = x \in A$ ise sağlanır.

*Zaman.* Uzunluğu en çok $|x|$ olan kelimeler üzerinde en çok $|x|$ ters hesaplarız, sonra da $f$'nin veya $g^{-1}$'in bir değerini hesaplarız. Bu polinomdur ve $h^{-1}$ için de durum benzerdir.
:::

::: figure fig:npcr-zigzag {fig=d14-npcr-zigzag width=0.85}
Kelimelerin iki kopyası arasında üç zincir; bir noktanın yüksekliği kelimenin uzunluğudur. Oklar $f$ ve $g$'nin değerleridir. Kalın oklar $h$'nin aldığı çiftlerdir: solda başlayan ilk zincirde $f$'nin çiftleri, öbür ikisinde ise geriye doğru $g$'nin çiftleri.
:::

Demek ki $\mathrm{SAT}$, $\mathrm{3SAT}$ ve $\mathrm{CLIQUE}$ üç adı olan tek bir kümedir. Berman ve Hartmanis'in kontrol ettiği bütün öbür doğal NP-tam problemler de doldurulabilirdi.

::: remark rem:npcr-conjecture (İzomorfizma sanısı)
Bütün NP-tam kümelerin polinom zamanda birbirine izomorf olduğunu söyleyen sanıya [[berman-hartmanis-conjecture|**Berman ve Hartmanis'in izomorfizma sanısı**]] (isomorphism conjecture of Berman and Hartmanis) denir. Sanı 24 Aralık 2026 tarihinde çözülmemiştir. $\mathrm{P} \neq \mathrm{NP}$ olmasını gerektirir. Çünkü $\mathrm{P} = \mathrm{NP}$ ise sonlu $\{1\}$ kümesi NP-tamdır ve sonsuz $\mathrm{SAT}$ kümesine izomorf değildir.
:::

Birçok araştırmacı sanıdan kuşku duyar. $f$, hesaplanması kolay ve tersini almak zor olan, hiçbir kelimeyi polinom ölçüsünden fazla kısaltmayan birebir bir fonksiyon olsun. O zaman $f(\mathrm{SAT})$ NP-tamdır, ama bu kümenin nasıl doldurulacağı açık değildir. Sanı, hiçbir seyrek kümenin NP-tam olmamasını gerektirir. Çünkü $\mathrm{SAT}$'ın uzunluğu en çok $n$ olan üstel sayıda kelimesi vardır ve $h$ kelimeleri en çok polinom ölçüsünde uzatır. Bu sonuç, $\mathrm{P} \neq \mathrm{NP}$ ise bir teoremdir ve onu bundan sonra ispatlıyoruz.

::: check chk:npcr-isomorphism
1. $(x_1 \vee x_2) \wedge (x_1 \vee x_2) \wedge (x_5) \wedge (x_5) \wedge (\neg x_6) \wedge (x_7)$ formülünün kodunu çözün.
2. Bütün $x$ kelimeleri için $f(x) = x0$ ve $g(x) = x1$ olsun. $h(1)$, $h(01)$ ve $h(0)$ değerlerini bulun.
3. İspat, $f$ ve $g$'nin yalnızca birebir olduğunu değil, kelimeleri uzattığını da nerede kullanır?
:::

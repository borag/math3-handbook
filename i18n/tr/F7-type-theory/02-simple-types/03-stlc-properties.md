---
title: Temel özellikler
source: content/F7-type-theory/02-simple-types/03-stlc-properties.md
source_hash: "b25f1eee"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda, sonraki bütün ispatların kullandığı tipleme olgularını ispatlıyoruz. Bir bağlam büyüyebilir, bir tipleme kural kural parçalanabilir, tipli bir terim kendi tipindeki bir değişkenin yerine konabilir ve bir β-adımı tipi korur. Bunların sonuncusu **özne indirgemesi**dir (subject reduction). Karşıtı doğru değildir ve kısım bunu gösteren bir terimle biter.

İfadeler Curry biçiminde, saf λ-terimleri için verilir. İspatlar hiçbir değişiklik olmadan Church biçiminde de işler, çünkü kuralların şekli iki biçimde de aynıdır (@sec:stlc-rules) ve her ispat kuralları tek tek dolaşır. İki biçimin ayrıldığı yerde ifade bunu belirtir.

## Zayıflatma ve üretim

$\Gamma$'nın her $x : A$ öğesi $\Delta$'nın da bir öğesiyse $\Gamma \subseteq \Delta$ yazın. O zaman $\Delta$'nın $\Gamma$'dan daha çok öğesi olabilir ve öğeler başka bir sırada olabilir.

::: proposition prop:stlc-weakening (Serbest değişkenler ve zayıflatma)
$\Gamma \vdash M : A$ olsun.

1. $M$'nin her serbest değişkeni $\operatorname{dom}(\Gamma)$ içindedir.
2. $\Gamma \subseteq \Delta$ ise $\Delta \vdash M : A$ olur.
3. $\Gamma'$, $\Gamma$'nın değişkenleri $\operatorname{FV}(M)$ içinde olan kısmıysa $\Gamma' \vdash M : A$ olur.
:::

::: proof
1\. ve 2. maddeler, $\Gamma \vdash M : A$ türetiminin yüksekliği üzerinden tümevarımla, bütün $\Delta$ için aynı anda ispatlanır. Son kural var ise $M = x$ olur ve $x : A$, $\Gamma$ içindedir; yani $x \in \operatorname{dom}(\Gamma)$ olur. $x : A$ aynı zamanda $\Delta$ içindedir, bu yüzden var kuralı $\Delta \vdash x : A$ verir. Son kural ${\to}\mathrm{E}$ ise iki madde de iki öncül için tümevarım hipotezinden çıkar, çünkü $\operatorname{FV}(P Q) = \operatorname{FV}(P) \cup \operatorname{FV}(Q)$.

Son kural ${\to}\mathrm{I}$ ise $M = \lambda x.P$, $A = B \to C$ ve $\Gamma, x : B \vdash P : C$ olur. 1. madde için tümevarım hipotezi $\operatorname{FV}(P) \subseteq \operatorname{dom}(\Gamma) \cup \{ x \}$ verir ve $\operatorname{FV}(\lambda x.P) = \operatorname{FV}(P) \setminus \{ x \}$ olur. 2. madde için $x$ değişkeni $\operatorname{dom}(\Delta)$ içinde olabilir. Önce adını değiştirin: $\Delta$ içinde ve türetimin hiçbir yerinde geçmeyen bir $x'$ seçin. $\Gamma, x : B \vdash P : C$ türetiminde her yerde $x$ yerine $x'$ yazmak, aynı yükseklikte bir $\Gamma, x' : B \vdash P[x := x'] : C$ türetimi verir, çünkü her kural kural olarak kalır. Tümevarım yükseklik üzerinde olduğundan hipotez bu türetime uygulanır; $\Gamma, x' : B \subseteq \Delta, x' : B$ olduğundan $\Delta, x' : B \vdash P[x := x'] : C$ elde edilir. Sonra ${\to}\mathrm{I}$ kuralı $\Delta \vdash \lambda x'.P[x := x'] : B \to C$ verir ve $\lambda x'.P[x := x'] =_\alpha \lambda x.P$ olur. 3. madde @exr:stlc-strengthening alıştırmasıdır.
:::

::: lean prop:stlc-weakening
:::

2\. madde, $\Delta$, $\Gamma$'nın yeniden sıralanmış hâli olduğunda bir bağlamın sırasının önemli olmadığını gösterir. 3. madde, kapalı ve tiplenebilir bir terimin boş bağlamda bir tipi olduğunu gösterir.

::: proposition prop:stlc-generation (Üretim lemması)
1. $\Gamma \vdash x : A$ ise $x : A$, $\Gamma$ içindedir.
2. $\Gamma \vdash M N : B$ ise $\Gamma \vdash M : A \to B$ ve $\Gamma \vdash N : A$ olacak şekilde bir $A$ tipi vardır.
3. $\Gamma \vdash \lambda x.M : C$ ve $x \notin \operatorname{dom}(\Gamma)$ ise bir $A$ ve $B$ için $C = A \to B$ ve $\Gamma, x : A \vdash M : B$ olur. Church biçiminde, $\lambda x{:}A.M$ terimiyle, $A$ tipi $\lambda$ üzerinde yazılı olan tiptir.
4. Tiplenebilir bir terimin her alt terimi tiplenebilirdir.
:::

::: proof
Her terim biçimi yalnızca bir kuralın sonucudur. Bu yüzden $\Gamma \vdash M : A$ türetiminin son kuralı, $M$ değişkense var, $M$ uygulamaysa ${\to}\mathrm{E}$, $M$ soyutlamaysa ${\to}\mathrm{I}$ olur. 1. ve 2. maddeler var ve ${\to}\mathrm{E}$ kurallarının öncülleridir. 3. maddede son kural ${\to}\mathrm{I}$ olur ve $\lambda x'.M' =_\alpha \lambda x.M$ olacak şekilde bir $\Gamma, x' : A \vdash M' : B$ öncülü vardır; @prop:stlc-weakening ispatındaki gibi bu türetimde $x'$ yerine $x$ yazmak $\Gamma, x : A \vdash M : B$ verir. 4. madde, terim üzerinden tümevarımla 2. ve 3. maddelerden çıkar: bir uygulamanın parçalarının $\Gamma$ bağlamında tipleri vardır ve bir soyutlamanın gövdesinin $\Gamma, x : A$ bağlamında bir tipi vardır.
:::

::: lean prop:stlc-generation
:::

Üretim lemması aşağıdaki her ispatta, bir terim hakkındaki yargıdan parçaları hakkındaki yargılara geçmek için kullanılır. Türetimler üzerindeki her tümevarımla ispatın terimler üzerindeki bir tümevarımla ispat olarak da okunabilmesinin nedeni budur.

::: proposition prop:stlc-unique-type (Tiplerin tekliği)
Church biçiminde $\Gamma \vdash M : A$ ve $\Gamma \vdash M : A'$ ise $A = A'$ olur.
:::

::: proof
$M$ üzerinden tümevarımla. $M = x$ ise @prop:stlc-generation önermesinin 1. maddesi gereğince $x : A$ ve $x : A'$ ikisi de $\Gamma$ içindedir ve $\Gamma$'nın $x$ için tek bir öğesi vardır; yani $A = A'$ olur. $M = \lambda x{:}B.P$ ise 3. madde gereğince $A = B \to C$ ve $A' = B \to C'$ olur, $\Gamma, x : B \vdash P : C$ ve $\Gamma, x : B \vdash P : C'$ geçerlidir; tümevarım hipotezi $C = C'$ verir. $M = P Q$ ise 2. madde $\Gamma \vdash P : B \to A$ ve $\Gamma \vdash P : B' \to A'$ verir; $P$ için tümevarım hipotezi $B \to A = B' \to A'$ verir, yani $A = A'$ olur.
:::

::: lean prop:stlc-unique-type
:::

Curry biçiminde önerme doğru değildir: $\vdash \lambda x.x : o \to o$ ve $\vdash \lambda x.x : (o \to o) \to o \to o$ geçerlidir. Soyutlama durumu, ispatın $\lambda$ üzerindeki tipe ihtiyaç duyduğu yerdir. Lean Church biçimindedir ve `#check` bir terimin tek tipini yazdırır:

```lean
#check fun (x : Nat) => x
#check fun (f : Nat → Nat) (x : Nat) => f (f x)
```

Lean `fun x => x : Nat → Nat` ve `fun f x => f (f x) : (Nat → Nat) → Nat → Nat` çıktılarını verir.

::: proposition prop:stlc-no-omega (Kendine uygulamanın tipi yoktur)
Hiçbir tiplenebilir terimin, bir $x$ değişkeni için $x x$ biçiminde bir alt terimi yoktur. Bu yüzden $\lambda x.x x$, $\Omega = (\lambda x.x x)(\lambda x.x x)$ ve $Y = \lambda f.(\lambda x.f(x x))(\lambda x.f(x x))$ terimlerinin hiçbir bağlamda tipi yoktur.
:::

::: proof
@prop:stlc-generation önermesinin 4. maddesi gereğince $x x$'in tipi olmadığını göstermek yeterlidir. $\Gamma \vdash x x : B$ ise 2. madde $\Gamma \vdash x : A \to B$ ve $\Gamma \vdash x : A$ olacak şekilde bir $A$ verir ve 1. madde $x : A \to B$ ile $x : A$'nın $\Gamma$ içinde olduğunu verir. $\Gamma$'nın $x$ için tek bir öğesi olduğundan $A = A \to B$ olur. Ama bir ağaç olarak $A \to B$ tipinin düğümleri, parçası olan $A$'nınkilerden daha çoktur, bu yüzden iki tip eşit değildir.
:::

::: lean prop:stlc-no-omega
:::

## Yerine koyma ve özne indirgemesi

::: proposition prop:stlc-substitution (Tipleme için yerine koyma lemması)
$\Gamma, x : A \vdash M : B$ ve $\Gamma \vdash N : A$ ise $\Gamma \vdash M[x := N] : B$ olur.
:::

::: proof
$M$ üzerinden tümevarımla, bütün $\Gamma$ ve $B$ için aynı anda. $\Gamma, x : A \vdash M : B$ ve $\Gamma \vdash N : A$ olsun.

$M = x$ ise @prop:stlc-generation önermesinin 1. maddesi gereğince $B = A$ olur ve $M[x := N] = N$'nin tipi $A$'dır. $M = y$ ve $y \ne x$ ise $y : B$, $\Gamma$ içindedir ve $M[x := N] = y$'nin tipi var kuralıyla $\Gamma$ içinde $B$'dir. $M = P Q$ ise 2. madde, bir $C$ için $\Gamma, x : A \vdash P : C \to B$ ve $\Gamma, x : A \vdash Q : C$ verir; tümevarım hipotezi $\Gamma \vdash P[x := N] : C \to B$ ve $\Gamma \vdash Q[x := N] : C$ verir ve ${\to}\mathrm{E}$ kuralı $\Gamma \vdash (P Q)[x := N] : B$ verir.

$M = \lambda y.P$ ise $y$'nin adını, $y \ne x$, $y \notin \operatorname{dom}(\Gamma)$ ve $y \notin \operatorname{FV}(N)$ olacak şekilde değiştirin. O zaman @def:ulc-substitution gereğince $M[x := N] = \lambda y.P[x := N]$ olur. 3. madde, $\Gamma, x : A, y : C \vdash P : D$ olacak şekilde $B = C \to D$ verir; @prop:stlc-weakening gereğince bu aynı zamanda $\Gamma, y : C, x : A \vdash P : D$ demektir ve $\Gamma, y : C \vdash N : A$ olur. $\Gamma, y : C$ bağlamıyla tümevarım hipotezi $\Gamma, y : C \vdash P[x := N] : D$ verir ve ${\to}\mathrm{I}$ kuralı $\Gamma \vdash \lambda y.P[x := N] : C \to D$ verir.
:::

::: lean prop:stlc-substitution
:::

Lemma, mantığın bir kuralının tipli biçimidir: $B$, $\Gamma$ ve $A$'dan çıkıyorsa ve $A$, $\Gamma$'dan çıkıyorsa $B$, $\Gamma$'dan çıkar. $A$'nın ispatı, $B$'nin ispatının $A$ varsayımını kullandığı her yere konur. Bölüm 3'te yerine koymanın okunuşu budur.

::: theorem thm:stlc-subject-reduction (Özne indirgemesi)
$\Gamma \vdash M : A$ ve $M \to_\beta N$ ise $\Gamma \vdash N : A$ olur. Yani $\Gamma \vdash M : A$ ve $M \twoheadrightarrow_\beta N$ ise $\Gamma \vdash N : A$ olur.
:::

::: proof
$\to_\beta$ tanımı (@def:ulc-beta-eta) üzerinden tümevarımla, bütün $\Gamma$ ve $A$ için aynı anda. Fikri taşıyan durum kökteki adımdır: $M = (\lambda x.P) Q \to_\beta P[x := Q] = N$ ve ad değiştirmeden sonra $x \notin \operatorname{dom}(\Gamma)$. @prop:stlc-generation önermesinin 2. maddesi, $\Gamma \vdash \lambda x.P : B \to A$ ve $\Gamma \vdash Q : B$ olacak şekilde bir $B$ tipi verir. 3. maddeyi bunlardan birincisine uygulamak $\Gamma, x : B \vdash P : A$ verir; $x$'in tipi olan $B$ aynı $B$'dir, çünkü $B \to A = B' \to A'$ eşitliği $B = B'$ olmasını gerektirir. Şimdi @prop:stlc-substitution, $\Gamma \vdash P[x := Q] : A$ verir.

Diğer durumlar terimin içindeki adımlardır. $M = P Q \to_\beta P' Q = N$ ve $P \to_\beta P'$ ise 2. madde $\Gamma \vdash P : B \to A$ ve $\Gamma \vdash Q : B$ verir; tümevarım hipotezi $\Gamma \vdash P' : B \to A$ verir ve ${\to}\mathrm{E}$ kuralı $\Gamma \vdash P' Q : A$ verir. Argümandaki bir adım da aynıdır. $M = \lambda x.P \to_\beta \lambda x.P' = N$ ise 3. madde $A = B \to C$ ve $\Gamma, x : B \vdash P : C$ verir, tümevarım hipotezi $\Gamma, x : B \vdash P' : C$ verir ve ${\to}\mathrm{I}$ kuralı $\Gamma \vdash \lambda x.P' : A$ verir. İkinci cümle adım sayısı üzerinden tümevarımla çıkar.
:::

::: lean thm:stlc-subject-reduction
:::

Demek ki β-adımları tipleri korur. Tipli bir dilin bu özelliği, programlarının çalışırken yanlış gitmemesidir: $A$ tipindeki bir programın hesapladığı değer yine $A$ tipindedir. Curry biçiminde bir adım tipler kümesini büyütebilir: $N$, $M$'nin her tipini korur ve daha çok tipi olabilir. `ExampleTypable`, teoremi boyutu en çok $10$ olan bütün kapalı terimler üzerinde test eder; burada boyut, Bölüm 1'deki gibi ağacın düğüm sayısıdır. Tiplenebilir her $M$ terimi ve onun her tek adımlı indirgenmiş terimi $N$ için, @sec:stlc-inference kısmının tanımladığı esas tipleri hesaplar ve $N$'nin tiplenebilir olduğunu, $M$'nin her tipinin $N$'nin de bir tipi olduğunu denetler. Çıktısı `10180 6376 5417 301` satırıyla başlar.

Boyutu en çok $10$ olan $10\,180$ kapalı terim vardır ve bunların $6376$ tanesi tiplenebilirdir. Toplam $5417$ tek adımlı indirgenmiş terimleri vardır ve test hiçbir başarısızlık bulmaz. $301$ çiftte indirgenmiş terimin tipleri terimin tiplerinden kesin olarak fazladır. Aramanın sırasına göre bunların ilki şudur:
$$ \lambda x.\lambda y.(\lambda z.y)(y x) \;:\; \alpha \to (\alpha \to \beta) \to \alpha \to \beta, \qquad \lambda x.\lambda y.y \;:\; \alpha \to \beta \to \beta. $$
Soldaki terim $y$'yi $x$'e uygular, bu yüzden $y$'nin tipi $x$'in tipini argüman olarak almalıdır. Adım $y x$'i siler ve indirgenmiş terim artık iki tipi birbirine bağlamaz.

Teoremin karşıtı olan özne genişlemesi doğru değildir: tiplenebilir bir indirgenmiş terimi olan bir terimin tiplenebilir olması gerekmez. `ExampleTypable_expansion` kapalı terimleri boyuta göre arar ve tipi olmayan, ama tiplenebilir bir indirgenmiş terimi olan ilk terim şudur:
$$ \lambda x.(\lambda y.x)(x x) \to_\beta \lambda x.x \;:\; \alpha \to \alpha. $$
Sol tarafın $x x$ alt terimi vardır, bu yüzden @prop:stlc-no-omega gereğince tipi yoktur; ama adım $x x$'i siler. $\lambda y.x$ fonksiyonu argümanını yok sayar ve tipi olmayan kısım bu argümandır. Demek ki tiplenebilir terimler kümesi indirgemeye göre kapalıdır ama genişlemeye göre kapalı değildir. Tipli hesabın da tipsiz hesaptan daha az denklemi vardır: $(\lambda y.x)(x x) =_\beta x$ tipsiz terimler arasında geçerlidir, ama yalnızca bir tarafı tipli bir terimdir.

::: check chk:stlc-properties
1. @prop:stlc-generation kullanarak $\lambda x.\lambda y.x y(y x)$ teriminin boş bağlamda tipi olmadığını gösterin.
2. $(\lambda x.x)(\lambda y.y) \to_\beta \lambda y.y$ adımında indirgenmiş terimin esas tipi $\alpha \to \alpha$'dır. Soldaki terimin esas tipi nedir ve adım tipler kümesini büyütür mü?
3. @prop:stlc-substitution ispatı $y \notin \operatorname{FV}(N)$ koşulunu nerede kullanır?
:::

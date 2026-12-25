---
title: Modüllerin genişlemeleri
source: content/A6-modules/02-exact-sequences/05-exsq-extensions.md
source_hash: "57b5baae"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Denk genişlemeler

İki modül $A$ ve $C$ verilsin. $A$'nın bir kopyasını içeren ve bölüm modülü $C$ olan bütün $E$ modüllerini soruyoruz. A3 aynı soruyu gruplar için sormuştu. Modüllerde cevap daha düzenlidir ve bu kısım cevabı $A = C = \mathbb{Z}/p$ için bulur.

::: definition def:exsq-module-extension (Modül genişlemesi)
$A$ ve $C$ sol $R$-modüller olsun. Bir $0 \to A \xrightarrow{f} E \xrightarrow{g} C \to 0$ kısa tam dizisine $C$'nin $A$ ile bir **modül genişlemesi** (extension of modules) denir. $C$'nin $A$ ile iki $E$ ve $E'$ genişlemesi için $\varphi f = f'$ ve $g' \varphi = g$ olacak biçimde, yani şu diyagramı değişmeli yapan bir $\varphi: E \to E'$ homomorfizması varsa bu genişlemelere *denk* denir:
$$ \begin{array}{ccccccccc} 0 & \to & A & \xrightarrow{f} & E & \xrightarrow{g} & C & \to & 0 \\ & & \| & & \downarrow{\scriptstyle \varphi} & & \| & & \\ 0 & \to & A & \xrightarrow{f'} & E' & \xrightarrow{g'} & C & \to & 0 \end{array} $$ {#eq:exsq-equivalence}
:::

::: lean def:exsq-module-extension
:::

Kısa beş lemması (@prop:exsq-short-five) gereğince $\varphi$ bir izomorfizmadır ve tersi de yine böyle bir dönüşümdür. Demek ki denklik bir denklik bağıntısıdır: $\varphi = \mathrm{id}$ ile yansıyandır, $\varphi^{-1}$ ile simetriktir ve bileşke ile geçişkendir. *Parçalanan genişleme* $0 \to A \to A \oplus C \to C \to 0$ dizisidir. @thm:modh-split gereğince bir genişleme ancak ve ancak parçalanıyorsa buna denktir.

Denklik, $E \cong E'$ olmasından daha fazlasını ister. İzomorfizma, $A$ üzerinde ve $C$ üzerinde birim dönüşüm olmalıdır. Şimdi bunun gerçek bir kısıt olduğunu göreceğiz.

## ℤ/p'nin ℤ/p ile genişlemeleri

::: proposition prop:exsq-zp-extensions (ℤ/p'nin ℤ/p ile genişlemeleri) {lean="none: the classification needs a count of all equivalence classes of extensions, a long case analysis that is not in Lean yet"}
$p$ bir asal sayı olsun. $\mathbb{Z}/p$'nin $\mathbb{Z}/p$ ile $\mathbb{Z}$-modül olarak genişlemelerinin tam olarak $p$ sınıfı vardır. Bir sınıf parçalanandır ve orta modülü $\mathbb{Z}/p \oplus \mathbb{Z}/p$'dir. Diğer $p - 1$ sınıfın hepsinin orta modülü $\mathbb{Z}/p^2$'dir.
:::

::: proof
$0 \to \mathbb{Z}/p \xrightarrow{f} E \xrightarrow{g} \mathbb{Z}/p \to 0$ bir genişleme olsun. $g(e) = 1$ olacak şekilde bir $e \in E$ seçin. O zaman $g(pe) = p \cdot 1 = 0$ olur. Dolayısıyla $pe \in \ker g = \operatorname{im} f$ ve $f$ birebir olduğu için $pe = f(c)$ eşitliğini sağlayan tek bir $c \in \mathbb{Z}/p$ vardır.

*$c$ sayısı $e$ seçimine bağlı değildir.* Başka bir seçim $a \in \mathbb{Z}/p$ için $e + f(a)$'dır ve $\mathbb{Z}/p$ içinde $pa = 0$ olduğundan $p(e + f(a)) = pe + f(pa) = pe$ olur.

*$E$'nin her elemanı $f(a) + je$ biçimindedir.* $x \in E$ için $g(x) = j \bmod p$ olacak şekilde bir $j$ tam sayısı alın. O zaman $g(x - je) = 0$ olur. Dolayısıyla bir $a$ için $x - je = f(a)$ elde edilir.

*Denk genişlemelerin $c$ değeri aynıdır.* $\varphi: E \to E'$ bir denklik olsun. O zaman $g'(\varphi(e)) = g(e) = 1$ olur. Yani $\varphi(e)$, $E'$ içinde $1$'in bir ön görüntüsüdür ve $p\varphi(e) = \varphi(f(c)) = f'(c)$ olur. Böylece $c' = c$ bulunur.

*Aynı $c$ değerine sahip genişlemeler denktir.* $e'$, $E'$ içinde $1$'in $pe' = f'(c)$ koşulunu sağlayan bir ön görüntüsü olsun. $\varphi(f(a) + je) = f'(a) + je'$ olarak tanımlayın. Bunun iyi tanımlı olduğunu görmek için $f(a) + je = f(b) + ke$ olsun. $g$ uygulayın: o zaman $j \equiv k \pmod p$ olur, yani bir $t$ için $k = j + tp$ yazılır. O zaman $f(a) = f(b) + tpe = f(b + tc)$ olur, dolayısıyla $a = b + tc$ ve $f'(a) + je' = f'(b) + tf'(c) + je' = f'(b) + tpe' + je' = f'(b) + ke'$ bulunur. $\varphi$ toplamsaldır. $\varphi f = f'$ ve $g'\varphi = g$ eşitlikleri formülünden gelir.

*Her $c$ ortaya çıkar.* $c = 0$ için, $e = (0, 1)$ elemanının $pe = 0$ sağladığı parçalanan genişlemeyi alın. $c \neq 0$ için $E = \mathbb{Z}/p^2$ alın, $g(x) = x \bmod p$ ve $f(a) = p c^{-1} a$ olsun. Burada $c^{-1}$, $c$'nin $p$ modülünde tersidir ve $c^{-1}a$ bir tam sayı olarak okunur. Bu $f$ iyi tanımlı ve birebirdir, görüntüsü $p\mathbb{Z}/p^2 = \ker g$'dir ve $e = 1$ ile $pe = p = f(c)$ elde ederiz.

Demek ki sınıflar, $\mathbb{Z}/p$'nin $c$ elemanlarına karşılık gelir. $c \neq 0$ olduğunda $f(c)$ elemanının mertebesi $p$'dir, dolayısıyla $e$'nin mertebesi $p^2$'dir ve $E$'nin mertebesi $p^2$'dir. Yani $E$ devirlidir, $E \cong \mathbb{Z}/p^2$.
:::

@fig:exsq-extensions, $p = 3$ için üç sınıfı çiziyor.

::: figure fig:exsq-extensions {fig=a6-exsq-extensions width=0.95}
$\mathbb{Z}/3$'ün $\mathbb{Z}/3$ ile genişlemelerinin üç sınıfı. Solda: parçalanan genişleme $\mathbb{Z}/3 \oplus \mathbb{Z}/3$. Ortada ve sağda: $f(x) = 3x$ ile $\mathbb{Z}/9$, ve $g(1) = 1$ ya da $g(1) = 2$. Renkli noktalar $1$'in üzerinde yer alır. Son ikisinin orta modülü aynıdır ama denk değildirler.
:::

::: example ex:exsq-same-middle (Aynı orta modül, iki sınıf)
$p = 3$ alın ve $f(x) = f'(x) = 3x$ olmak üzere $E = E' = \mathbb{Z}/9$ olsun. $g(x) = x \bmod 3$ ve $g'(x) = 2x \bmod 3$ olsun. İki satır da tamdır. $E$ içinde $1$'in ön görüntüsü olarak $e = 1$ alınır ve $3e = 3 = f(1)$ olduğundan $c = 1$ olur. $E'$ içinde $g'(2) = 4 \bmod 3 = 1$ olduğundan $1$'in ön görüntüsü olarak $e' = 2$ alınır ve $3e' = 6 = f'(2)$ olduğundan $c' = 2$ olur. İki genişleme denk değildir, ama orta modülleri eşittir. $\varphi f = f'$ koşulunu sağlayan bir $\mathbb{Z}/9$ izomorfizması $3$'ü sabit tutmalıdır, yani $u \equiv 1 \pmod 3$ olan tersinir bir elemanla çarpmadır. O zaman $g'\varphi(1) = 2u \bmod 3 = 2$ olur, oysa $g(1) = 1$'dir.
:::

## Baer toplamı

$C$'nin $A$ ile genişlemelerinin sınıfları bir değişmeli grup oluşturur. Baer, iki genişlemenin toplamını 1934'te tanımladı [@baer1934]. $E \oplus E' \to C \oplus C$ dönüşümünün $C$'nin köşegeni üzerindeki geri çekmesini alın, sonra $A$'nın karşı köşegenine bölün. Sıfır, parçalanan sınıftır. $C = A = \mathbb{Z}/p$ için Baer toplamı değişmezleri toplar: $c$ sınıfı ile $c'$ sınıfının toplamı $c + c'$ sınıfıdır. Yani sınıflar grubu $\mathbb{Z}/p$'dir. A10 bu gruba $\operatorname{Ext}^1_R(C, A)$ adını verir ve onu $C$'nin bir projektif çözülümünden hesaplar. Bölüm 3 bu yöntemin ilk adımını verir.

::: check chk:exsq-extensions
1. $f(x) = 10x$ ve $g(x) = x \bmod 5$ olan $0 \to \mathbb{Z}/5 \xrightarrow{f} \mathbb{Z}/25 \xrightarrow{g} \mathbb{Z}/5 \to 0$ genişlemesinin $c$ değişmezini bulun.
2. $0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$ genişlemelerinin hepsi denk midir? Kaç sınıf vardır?
3. $f(x) = (x, x)$ ve $g(x, y) = x + y$ olan $0 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \oplus \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$ dizisi neden parçalanır?
:::

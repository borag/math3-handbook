---
title: İdempotentleri kaldırma
source: content/A6-modules/12-jacobson-radical/06-jrad-idempotents.md
source_hash: "7ec9427c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kaldırma adımı

$N$, $R$'nin iki yanlı bir ideali olsun ve $a \in R$ elemanının $R/N$ içindeki görüntüsü idempotent olsun, yani $a^2 - a \in N$. $e - a \in N$ olacak şekilde bir $e$ idempotenti arıyoruz. $R = \mathbb{Z}/72$ halkasında ve $N = (6)$ için $a = 3$ elemanı için $a^2 - a = 6 \in N$ olur ve $3$ idempotent değildir. Şu adım
$$ a \mapsto b = 3a^2 - 2a^3 $$
Newton yöntemi gibi çalışır: hatanın karesini alır. $n = a^2 - a$ ve $c = 1 - 2a$ yazalım. O zaman $b - a = nc$ olur ve $c^2 = 1 + 4n$ olduğundan
$$ b^2 - b = n + 2anc + n^2c^2 - nc = n(1 - c^2) + n^2c^2 = n^2(4n - 3) . $$
$a$, $n$, $b$ ve $c$ elemanları $a$'nın polinomlarıdır, bu yüzden birbiriyle değişmelidirler ve hesap her halkada geçerlidir.

::: theorem thm:jrad-lifting-idempotents (İdempotentleri kaldırma)
$N$, $R$'nin nil iki yanlı bir ideali olsun ve $a \in R$ için $n = a^2 - a \in N$ olsun. $a_0 = a$ ve $a_{i+1} = 3a_i^2 - 2a_i^3$ tanımlayalım. $n^m = 0$ ve $2^k \geq m$ ise $e = a_k$ elemanı, $e - a \in N$ olan bir idempotenttir.
:::

::: proof
Tümevarımla gösteririz: $a_i - a \in N$ ve $a_i^2 - a_i = n^{2^i} u_i$ olur; burada $u_i$, $a$'nın tam sayı katsayılı bir polinomudur. $i = 0$ için $u_0 = 1$ alın. $i$ için doğruysa $n_i = a_i^2 - a_i \in N$ olsun. Yukarıdaki hesap $a_{i+1} - a_i = n_i(1 - 2a_i) \in N$ olduğunu ve şu eşitliği verir:
$$ a_{i+1}^2 - a_{i+1} = n_i^2(4n_i - 3) = n^{2^{i+1}} u_i^2 (4n_i - 3) . $$
Böylece $e = a_k$ için $e - a \in N$ ve $e^2 - e = n^{2^k} u_k = 0$ olur.
:::

::: lean thm:jrad-lifting-idempotents
:::

$a = 3$ ile $\mathbb{Z}/72$ içinde adımlar $3 \mapsto 45 \mapsto 9$ şeklindedir (@fig:jrad-lifting). $a_i^2 - a_i$ hataları $6$, $36$ ve $0$'dır ve gerçekten $6^2 = 36$ ve $36^2 = 0$ olur. $9$ idempotenti ve onun tümleyeni $1 - 9 = 64$, $\mathbb{Z}/72 \cong \mathbb{Z}/8 \times \mathbb{Z}/9$ ayrışımını verir, çünkü $9 \equiv 1 \pmod 8$ ve $9 \equiv 0 \pmod 9$. Bunlar, $\mathbb{Z}/6 \cong \mathbb{Z}/2 \times \mathbb{Z}/3$ halkasının $3$ ve $4$ idempotentlerinin kaldırmalarıdır.

::: figure fig:jrad-lifting {fig=a6-jrad-lifting width=0.8}
$\mathbb{Z}/72$ halkasının $72$ elemanı bir çember üzerinde; $3 + (6)$ sınıfı işaretli: $3, 9, 15, \dots, 69$ olan on iki eleman. $a \mapsto 3a^2 - 2a^3$ adımı $3$'ü $45$'e, $45$'i $9$'a gönderir ve sınıfın dışına çıkmaz. $a^2 - a$ hataları $6$, $36$ ve $0$'dır, bu yüzden $9$ idempotenttir.
:::

::: algorithm alg:jrad-lift (Bir idempotenti kaldırma) {lean="none: the proof needs the explicit iteration and its bound on the number of steps, which are not in Lean yet"}
Girdi: bir $R$ halkası, bir nil $N$ idealine üyelik için bir test, $a^2 - a \in N$ olan bir $a$ elemanı ve adım sayısı için bir $s$ sınırı. Çıktı: $e - a \in N$ olan bir $e$ idempotenti.

1. $a^2 - a \in N$ olduğunu kontrol edin
2. en çok $s$ kez tekrarlayın: $a^2 = a$ ise durun; değilse $a$ yerine $3a^2 - 2a^3$ koyun ve yeni $a$'nın $N$ modülünde eski sınıfta olduğunu kontrol edin
3. $a^2 = a$ olduğunu kontrol edin ve $e = a$ döndürün
:::

`examples/A6/radical` içindeki `Lift` fonksiyonu, ihtiyaç duyduğu halka işlemlerine sahip her tip üzerinde çalışır. Testler onu $\mathbb{Z}/72$, $\mathbb{Z}/100$ ve $\mathbb{Z}/4$ üzerindeki $2 \times 2$ matrislerde çalıştırır.

```go file=examples/A6/radical/radical.go region=lift
for range maxSteps {
    e2 := r.Mul(e, e)
    if r.Equal(e2, e) {
        break
    }
    e = r.Sub(r.Scale(3, e2), r.Scale(2, r.Mul(e2, e))) // 3e^2 - 2e^3
    if !inN(r.Sub(e, a)) {
        return e, errors.New("radical: a step left the class of a")
    }
}
```

Tam bir idempotentler takımı da kaldırılır. $e_1, \dots, e_r$ idempotentleri, $i \neq j$ için $e_i e_j = 0$ ise ortogonaldir, $e_1 + \dots + e_r = 1$ ise tamdır.

::: proposition prop:jrad-lift-orthogonal (Ortogonal idempotentleri kaldırma)
$N$, $R$'nin nil iki yanlı bir ideali olsun ve $\bar e_1, \dots, \bar e_r$, $\bar R = R/N$ halkasının tam ortogonal idempotentleri olsun. O zaman görüntüleri $\bar e_i$ olan, $R$'nin tam ortogonal $e_1, \dots, e_r$ idempotentleri vardır.
:::

::: proof
$r$ üzerinden tümevarım. $r = 1$ için $\bar e_1 = 1$ ve $e_1 = 1$ olur. $r \geq 2$ için $\bar e_1$'i @thm:jrad-lifting-idempotents gereğince bir $e_1$ idempotentine kaldırın ve $f = 1 - e_1$ olsun. $S = fRf$ halkasının birimi $f$'dir ve elemanları olan $y$ için $e_1 y = y e_1 = 0$ olur. $S \to \bar f \bar R \bar f$ dönüşümü örtendir ve çekirdeği $S \cap N = fNf$'dir; bu, $S$'nin nil bir idealidir. $\bar f = 1 - \bar e_1$ ve $\bar e_1\bar e_i = \bar e_i\bar e_1 = 0$ olduğundan $\bar e_2, \dots, \bar e_r$ elemanları $\bar f \bar R \bar f$ içinde yer alır. Orada toplamı $\bar f$ olan tam ortogonal idempotentlerdir. Tümevarım gereğince bunlar, $S$'nin toplamı $f$ olan tam ortogonal $e_2, \dots, e_r$ idempotentlerine kaldırılır. O zaman $e_1, \dots, e_r$ ortogonaldir ve toplamları $e_1 + f = 1$ olur.
:::

::: lean prop:jrad-lift-orthogonal
:::

## Esas ayrışmaz modüller

$e$, $R$'nin bir idempotenti olsun ve $e = f + f'$ olsun; burada $f, f' \neq 0$ ortogonal idempotentlerdir. O zaman $Re = Rf \oplus Rf'$ olur. Burada $f = fe$ olduğundan $Rf \subseteq Re$ ve aynı biçimde $Rf' \subseteq Re$ olur. Ayrıca $x \in Re$ için $x = xe = xf + xf'$ olur ve $y = rf = sf'$ ise $y = yf = sf'f = 0$ olur. Tersine, $Re = A \oplus B$ ve $A, B \neq 0$ olsun ve $e = f + f'$ yazalım; burada $f \in A$ ve $f' \in B$. $x \in A$ için $x = xe = xf + xf'$ olur ve $xf \in A$, $xf' \in B$ olduğundan $xf = x$ ve $xf' = 0$ bulunur. $x = f$ alınca $f^2 = f$ ve $ff' = 0$ elde edilir. Her $x \in A$ için $xf = x$ ve $A \neq 0$ olduğundan $f \neq 0$ olur. Aynısı $B$ için de geçerlidir, bu yüzden $f$ ve $f'$ sıfırdan farklı ortogonal idempotentlerdir.

::: definition def:jrad-principal-indecomposable (Esas ayrışmaz modüller)
Bir $e \neq 0$ idempotenti sıfırdan farklı iki ortogonal idempotentin toplamı değilse, yani $Re$ ayrışmazsa, $e$'ye **ilkel idempotent** (primitive idempotent) denir. Sol Artin bir $R$ halkası için, $e$ bir ilkel idempotent olmak üzere $Re$ biçimindeki bir sol modüle **esas ayrışmaz modül** (principal indecomposable module) denir.
:::

::: lean def:jrad-principal-indecomposable
:::

$R$ sol Artin olsun ve $J = J(R)$ olsun. Yarı basit $\bar R = R/J$ halkasını basit sol ideallerin direkt toplamı olarak yazın: $\bar R = \bar R \bar e_1 \oplus \dots \oplus \bar R \bar e_r$; burada $\bar e_i$ tam ortogonal idempotentlerdir. @prop:jrad-lift-orthogonal gereğince bunlar $e_1, \dots, e_r$ idempotentlerine kaldırılır ve $R = Re_1 \oplus \dots \oplus Re_r$ olur. Bir $e$ idempotenti için $Re \to \bar R \bar e$ dönüşümü örtendir ve çekirdeği $Re \cap J = Je$'dir, çünkü $x \in Re$ için $x = xe$. Yani $Re/Je \cong \bar R \bar e$ olur. Bu bölüm modülü $Re$'nin tepesidir.

::: proposition prop:jrad-pim-simple (Esas ayrışmaz modüller ve basit modüller) {lean="none: the proof needs the lifting of idempotents and projective covers in several steps, a long argument that is not in Lean yet"}
$R$ sol Artin bir halka olsun ve $J = J(R)$ olsun.

1. $e$ bir ilkel idempotent ise $Re/Je$ basittir.
2. $e$ ve $f$ ilkel idempotentleri için ancak ve ancak $Re/Je \cong Rf/Jf$ ise $Re \cong Rf$ olur.
3. Her basit modül, yukarıdaki $e_i$ idempotentlerinden biri için $Re_i/Je_i$ modülüdür.

Böylece $P \mapsto P/JP$, izomorfizma farkıyla, esas ayrışmaz modüllerden basit modüllere bir birebir eşlemedir.
:::

::: proof
1. $Re \neq 0$ sonlu üreteçli olduğundan @thm:jrad-nakayama gereğince $Re/Je \neq 0$ olur. $\bar R$'nin $\bar R \bar e \cong Re/Je$ sol ideali yarı basittir. Basit değilse $\bar R \bar e = A \oplus B$ ve $A, B \neq 0$ olur ve $\bar e = \bar f + \bar f'$ biçiminde ortogonal idempotentler vardır. Bunlar $\bar e \bar R \bar e$ içinde yer alır, çünkü $\bar e \bar f = (\bar f + \bar f')\bar f = \bar f$ ve $\bar f \bar e = \bar f$. $eRe$ halkasının birimi $e$'dir ve $eRe \to \bar e \bar R \bar e$ dönüşümü örtendir; çekirdeği nilpotent olan $eJe$'dir. @prop:jrad-lift-orthogonal gereğince $e = f + f'$ olur; burada $f, f' \in eRe$ sıfırdan farklı ortogonal idempotentlerdir. Bu, $e$'nin ilkel olmasıyla çelişir.

2. Bir $Re \cong Rf$ izomorfizması $JRe = Je$'yi $Jf$ üzerine gönderir. Tersine, $\varphi : Re \to Rf/Jf$, $Re \to Re/Je$ ile izomorfizmanın bileşkesi olsun. $Re$, $R$'nin bir direkt toplam terimi olarak projektif olduğundan $\varphi$, bir $\psi : Re \to Rf$ dönüşümüne kaldırılır. O zaman $\psi(Re) + Jf = Rf$ olur, dolayısıyla @thm:jrad-nakayama gereğince $\psi$ örtendir. $Rf$ projektif olduğundan $\psi$ parçalanır ve $Re \cong Rf \oplus \ker \psi$ olur. $Re$ ayrışmaz ve $Rf \neq 0$ olduğundan $\ker \psi = 0$ olur.

3. $\bar e_i$'lerin seçimi gereğince $Re_i/Je_i \cong \bar R\bar e_i$ basittir. Yani her $e_i$ ilkeldir. $e_i = f + f'$ ve $f, f'$ sıfırdan farklı ortogonal idempotentler ise $Re_i/Je_i \cong Rf/Jf \oplus Rf'/Jf'$ olur. @thm:jrad-nakayama gereğince iki toplam teriminin ikisi de sıfırdan farklıdır; bu, basitlikle çelişir. Şimdi $S$ basit olsun. $S = \sum_i e_i S$ olduğundan, $e_i s \neq 0$ olan bir $i$ ve bir $s \in S$ vardır. $Re_i \to S$, $x \mapsto xs$ dönüşümü $0$ değildir, bu yüzden örtendir. $JS = 0$ olduğundan çekirdeği $Je_i$'yi içerir ve $Re_i/Je_i$ basittir. Yani çekirdek $Je_i$'dir ve $S \cong Re_i/Je_i$ olur.
:::

## İki örnek

**Üçgensel halka $T_2(k)$.** $E_{11}$ ve $E_{22}$ idempotentleri ilkeldir, çünkü $T_2(k)E_{jj}$, $j$. sütundur ve sütunlar, aşağıda hesaplandığı gibi ayrışmazdır. Böylece $T_2(k)$'nin iki esas ayrışmaz modülü vardır (@fig:jrad-pims):

- $P_1 = T_2(k) E_{11} = kE_{11}$, boyutu $1$. Basittir ve $P_1 \cong S_1$.
- $P_2 = T_2(k) E_{22} = kE_{12} + kE_{22}$, boyutu $2$. Radikali $JP_2 = kE_{12}$, $S_1$'in bir kopyasıdır ve tepesi $P_2/JP_2$, $S_2$'dir. $kE_{12}$ alt modülü, $0$ ve $P_2$ dışındaki tek alt modülüdür, bu yüzden $P_2$ ayrışmazdır.

$\bar e_1$'in kaldırmaları tek değildir: her $E_{11} + bE_{12}$, görüntüsü $\bar e_1$ olan bir $T_2(k)$ idempotentidir. Kaldırma adımı $T_3(k)$ içinde gerçekten iş görür: $a = E_{11} + E_{23}$ için $a^2 = E_{11}$ olur, yani $a^2 - a = -E_{23} \in J$ ve bir adım $3E_{11} - 2E_{11} = E_{11}$ verir.

::: figure fig:jrad-pims {fig=a6-jrad-pims width=0.8}
$T_2(k)$'nin iki esas ayrışmaz modülü. Solda: $P_1 = kE_{11}$, birinci sütun, basittir. Sağda: ikinci sütun $P_2$; $E_{22}$'nin görüntüsünün gerdiği $S_2$ tepesi, $kE_{12} \cong S_1$ radikalinin üstündedir. Ok, $E_{12}$ ile soldan çarpmadır ve $E_{22}$'yi $E_{12}$'ye gönderir.
:::

**Grup cebiri $\mathbb{F}_p[C_p]$.** Yereldir ve $R/J \cong \mathbb{F}_p$ olur. Yerel bir halkanın $e$ idempotenti $0$ ya da $1$'dir: toplamları $1$ olduğundan $e$ ve $1 - e$ elemanlarından biri tersinirdir ve $e(1 - e) = 0$ olur. Yani tek ilkel idempotent $1$'dir ve tek esas ayrışmaz modül $R$'dir. Tepesi tek basit modül $\mathbb{F}_p$'dir ve radikal katmanları, @fig:jrad-loewy içindeki $\mathbb{F}_2[C_4]$ örneğindeki gibi, $\mathbb{F}_p$'nin $p$ kopyasıdır.

::: check chk:jrad-idempotents
1. $\mathbb{Z}/6$ halkasının $3$ idempotentini $\mathbb{Z}/36$ halkasına kaldırın.
2. $a = E_{11} + E_{12}$, $T_2(k)$'nin bir idempotenti midir? $T_2(k) a = T_2(k) E_{11}$ midir? $T_2(k) a \cong T_2(k) E_{11}$ midir?
3. $\mathbb{Z}/72$ halkasının esas ayrışmaz modüllerini ve tepelerini bulun.
:::

---
title: "Modellerin denkliği"
source: content/F5-computability/04-partial-recursive/05-murec-equivalence.md
source_hash: "8a7befa5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hesaplanabilir fonksiyonun üç tanımı artık masada: yazmaç programlarıyla (@def:rgm-computable), Turing makineleriyle (@def:turm-computable) ve özyinelemeli terimlerle (@def:murec-partial-recursive). Bu tanımlar farklı yollarla, farklı ilkellerle yapıldı ve birbirleriyle uyuşuyor.

::: theorem thm:murec-equivalence (Modellerin denkliği) {lean="none: the proof needs the normal form and the programs for the partial recursive functions, which this library has not stated yet"}
$k \ge 1$ olmak üzere bir $f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ kısmi fonksiyonu için şunlar denktir:

1. $f$ bir yazmaç programıyla hesaplanabilir;
2. $f$ Turing hesaplanabilirdir;
3. $f$ kısmi özyinelemelidir.

Ayrıca $f$, ancak ve ancak tam ve hesaplanabilir ise tam özyinelemelidir.
:::

::: proof
1 ile 2 denktir, bu @thm:turm-equivalence ile görülür. 3 ise 1'i gerektirir, bu @thm:murec-recursive-computable ile görülür. 1 de 3'ü gerektirir, bu @thm:murec-normal-form ile görülür. Son cümle bunlardan çıkar, çünkü tam özyinelemeli bir fonksiyon, tam olan bir kısmi özyinelemeli fonksiyondur.
:::

@fig:murec-opening içindeki her ok bir derleyicidir: bir modeldeki bir tanımı, aynı fonksiyonu veren başka bir modeldeki bir tanıma çevirir. Bölüm 2'nin ve @sec:murec-to-machines içindeki derleyiciler, `tm` ve `mu` paketlerinin yaptığı gibi çalıştırılabilen programlardır. Yazmaç programlarından özyinelemeli terimlere giden ok da bir derleyicidir: $U(\mu s \, [\, T_k(e, x, s) \,])$ terimi $e$'den yazılır; $T_k$ ve $U$ bütün programlar için bir kez sabitlenmiştir.

Üç sınıf birbiriyle uyuştuğu için bu cilt *hesaplanabilir*, *kısmi özyinelemeli* ve *Turing hesaplanabilir* sözcüklerini aynı kısmi fonksiyonlar için kullanır ve bir akıl yürütmeyi en kısa yapan modeli seçer. Hesaplanabilir bir tam fonksiyon, tam özyinelemeli bir fonksiyonla aynıdır. Gösterge fonksiyonu hesaplanabilir olan bir kümeye *karar verilebilir* denir (@def:rgm-decidable). Bu, @def:murec-total-recursive anlamında *özyinelemeli* olmakla aynıdır.

## Dizgiler, tam sayılar ve listeler

Modeller sayılar üzerinde hesap yapar ve Bölüm 1'in kodları hesapları öteki sonlu nesnelere taşır. Dizgiler, tam sayılar ya da listeler üzerindeki bir fonksiyon, kodlar üzerinde doğurduğu fonksiyon hesaplanabilir olduğunda hesaplanabilirdir. Tam sayılar için $n \ge 0$ iken $\zeta(n) = 2n$ ve $n < 0$ iken $\zeta(n) = -2n - 1$ kodunu kullanırız. Bu kod $0, -1, 1, -2, 2, \dots$ sırasını $0, 1, 2, 3, 4, \dots$ olarak listeler. Doğal sayı listelerinin kodları @thm:rgm-sequence-coding içindedir, $\{1, \dots, b\}$ üzerindeki dizgilerin kodları ise @prop:rgm-strings içindeki $\operatorname{str}_b$ kodlarıdır.

::: proposition prop:murec-strings (Kodlar üzerinde hesap) {lean="none: the proof is long and is left to a later pass"}
Kodların aşağıdaki fonksiyonları ilkel özyinelemelidir.

1. $\{1, \dots, b\}$ üzerindeki dizgiler için: son harf, son harf çıkarılmış kalan, sona bir harf ekleme, uzunluk ve birleştirme.
2. Bir dizginin iki kodu arasındaki dönüşümler: $\operatorname{str}_b(w)$'den $\operatorname{code}(w)$'ye, yani $w$'nin harf dizisi olarak koduna, ve oradan geriye.
3. Tam sayılar için: $\zeta$ kodları üzerinde işaret, mutlak değer, toplama, çıkarma ve çarpma.
4. Listeler için: uzunluk, $i$. eleman, öne bir eleman ekleme, birleştirme ve tersine çevirme.
:::

::: proof
1. @prop:rgm-strings önermesinin 2. maddesi $\operatorname{last}(z) = \operatorname{rem}(z \mathbin{\dot -} 1, b) + 1$, $\operatorname{rest}(z) = \operatorname{quot}(z \mathbin{\dot -} \operatorname{last}(z), b)$ ve $z \mapsto bz + c$ dönüşümünü verir. Bunların hepsi $z > 0$ için ilkel özyinelemelidir ve $z = 0$ için durumlara ayırarak $0$ olarak tanımlanır. $\operatorname{rest}^{(n)}$, $\operatorname{rest}$'in $n$ kez uygulanmışı olsun; bu, $n$ üzerinde bir ilkel özyinelemedir. $z > 0$ için $\operatorname{rest}(z) < z$ olduğundan uzunluk $|z| = \mu n \le z \, [\, \operatorname{rest}^{(n)}(z) = 0 \,]$ olur. Birleştirme $(u, v) \mapsto u \cdot b^{|v|} + v$ ile verilir.
2. $\operatorname{str}_b$'den $\operatorname{code}$'ye: $S(z, 0) = 0$ ve $S(z, n + 1) = \operatorname{cons}(\operatorname{last}(\operatorname{rest}^{(n)}(z)), S(z, n))$ olsun. O zaman $S(z, n)$, son $n$ harfin sırayla kodudur ve dönüşüm $S(z, |z|)$ olur. Geri dönüşüm için: $V(w, 0) = 0$ ve $V(w, n + 1) = b \, V(w, n) + \operatorname{entry}(w, n + 1)$ olsun. O zaman $V(w, \operatorname{lh}(w))$, $w$'nin harflerinin $\operatorname{str}_b$ kodudur.
3. $z$ koduna sahip tam sayının işareti, $z$'nin paritesidir; mutlak değeri ise $\operatorname{quot}(z + \operatorname{rem}(z, 2), 2)$'dir. Her işlem, iki işarete göre durumlara ayrılarak tanımlanır; mutlak değerler üzerinde $+$, $\mathbin{\dot -}$ ve $\cdot$ kullanılır ve sonda $\zeta$ ile kodlanır. Örneğin ters işaretli iki tam sayının toplamının mutlak değeri $|a - b|$'dir ve bu $(a \mathbin{\dot -} b) + (b \mathbin{\dot -} a)$'ya eşittir.
4. Uzunluk, elemanlar ve $\operatorname{cons}$, @prop:prec-coding gereğince ilkel özyinelemelidir. $u$ ve $v$ listelerinin birleştirmesi $C(u, v, \operatorname{lh}(u))$'dur; burada $C(u, v, 0) = v$ ve $C(u, v, n + 1) = \operatorname{cons}(\operatorname{entry}(u, \operatorname{lh}(u) \mathbin{\dot -} n), C(u, v, n))$ olup $u$'nun elemanlarını sondan başa doğru $v$'nin önüne koyar. $u$'nun tersi $R(u, \operatorname{lh}(u))$'dur; burada $R(u, 0) = 0$ ve $R(u, n + 1) = \operatorname{cons}(\operatorname{entry}(u, n + 1), R(u, n))$ olur.
:::

Önermenin 2. maddesi, kod seçiminin neden önemli olmadığını gösterir. Dizgiler üzerindeki bir fonksiyon, ancak ve ancak öbür kod için hesaplanabilirse bir kod için hesaplanabilirdir, çünkü iki kod iki yanda da ilkel özyinelemeli dönüşümlerle birbirinden ayrılır. Aynı akıl yürütme, birbirinden hesaplanabilen herhangi iki kod için de işler. Bir Turing makinesi kelimeler üzerinde doğrudan hesap yapar. Dizgiler üzerinde, kodlar üzerinde hesap yapmakla aynı fonksiyonları verir. Bu, @thm:turm-equivalence teoreminden ve bir kelimeyi kodunun birli gösterimine çeviren ve geri çeviren Turing makinelerinden çıkar. Böyle makineler Bölüm 2'nin yöntemleriyle kurulabilir ve cilt bu olguyu kullanmaz.

::: check chk:murec-equivalence
1. $\zeta(-3)$, $\zeta(3)$ değerlerini ve $8$ koduna sahip tam sayıyı hesaplayın.
2. $z = \operatorname{str}_2(121) = 9$ için $|z|$, $S(z, 1)$, $S(z, 2)$ ve $S(z, |z|)$ değerlerini harf dizilerinin kodları olarak hesaplayın.
3. @fig:murec-opening içindeki hangi ok, Ackermann-Péter fonksiyonunun Turing hesaplanabilir olduğunu gösterir?
:::

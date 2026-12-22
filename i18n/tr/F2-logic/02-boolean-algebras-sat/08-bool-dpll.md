---
title: DPLL algoritması
source: content/F2-logic/02-boolean-algebras-sat/08-bool-dpll.md
source_hash: "99e64b38"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Doğruluk tablosu bütün $2^n$ atamayı dener. Değişkenleri tek tek belirleyen bir arama, bir tümce yanlış olur olmaz durabilir ve çoğu zaman bir değişkenin değerini tahmin etmek yerine çıkarabilir. Bu, M. Davis ve H. Putnam'ın 1960 tarihli yönteminin [@davis1960] M. Davis, G. Logemann ve D. Loveland'ın 1962 tarihli biçimindeki [@davis1962] fikridir. Bu yönteme, dört kişinin adından dolayı **DPLL algoritması** (DPLL algorithm) denir. Bugün kullanılan çözücüler ondan gelişmiştir.

## Üç kural

$S$ bir tümce kümesi ve $\ell$ bir literal olsun. $S|_\ell$, $\ell$ doğru yapıldığında $S$'den geriye kalan kümedir: $\ell$ içeren her tümceyi silin ve diğer her tümceden $\overline{\ell}$ literalini silin. $\ell$'nin değişkeni $S|_\ell$ içinde bulunmaz. $w(\ell) = 1$ olan bir $w$ ataması, ancak ve ancak $S|_\ell$'yi sağlıyorsa $S$'yi sağlar.

1. $S$, $\{\ell\}$ birim tümcesini içeriyorsa, $S$'yi sağlayan her atama $\ell$'yi doğru yapar. Bu yüzden $S$, ancak ve ancak $S|_\ell$ sağlanabilirse sağlanabilirdir. Bir $\{\ell\}$ birim tümcesi olduğu sürece $S$ yerine $S|_\ell$ almaya **birim yayılımı** (unit propagation) denir.
2. $\overline{\ell}$ hiçbir tümcede bulunmuyorsa $\ell$ literali $S$ içinde saftır. O zaman $S|_\ell$, $S$'nin bir alt kümesidir. $S|_\ell$'yi sağlayan bir atama, $\ell$ doğru yapıldığında da onu sağlamayı sürdürür ve o zaman $S$'yi de sağlar. Yani $S$, ancak ve ancak $S|_\ell$ sağlanabilirse sağlanabilirdir.
3. Her $\ell$ literali için $S$, ancak ve ancak $S|_\ell$ ya da $S|_{\overline{\ell}}$ sağlanabilirse sağlanabilirdir. Buna ayırma denir.

İlk iki kural hiçbir şey kaybettirmez ve arama gerektirmez. Yalnızca üçüncü kural tahmin yapar.

::: algorithm alg:bool-dpll (DPLL)
1. $S$ bir $\{\ell\}$ birim tümcesi ya da bir saf $\ell$ literali içerdiği sürece: $S$ yerine $S|_\ell$ alın ve $\ell$'yi doğru yapın
2. $S$ boşsa: “sağlanabilir” döndürün
3. $S$ boş tümceyi içeriyorsa: “sağlanamaz” döndürün
4. $S$'nin bir $\ell$ literalini seçin; $S|_\ell$ üzerinde DPLL “sağlanabilir” döndürüyorsa: “sağlanabilir” döndürün
5. $S|_{\overline{\ell}}$ üzerinde DPLL'nin cevabını döndürün
:::

::: proposition prop:bool-dpll-correct (DPLL'nin doğruluğu)
Sonlu her $S$ tümce kümesinde @alg:bool-dpll durur ve ancak ve ancak $S$ sağlanabilirse “sağlanabilir” döndürür. “Sağlanabilir” cevabına giderken doğru yaptığı literaller, diğer değişkenler için herhangi değerlerle birlikte, $S$'yi sağlayan bir atama verir.
:::

::: proof
$S$'nin değişken sayısı $n$ üzerinde güçlü tümevarım uygulayalım. $S$ yerine $S|_\ell$ almanın her seferinde bir değişken kalkar. Bu yüzden 1. adım en çok $n$ turda biter ve 1. ile 2. kurallar gereğince cevabı değiştirmez. Sonuç boşsa her atama onu sağlar. Boş tümceyi içeriyorsa hiçbir atama onu sağlamaz. Aksi hâlde 4 ve 5. adımlar DPLL'yi daha az değişkenli kümeler üzerinde çağırır. Tümevarım hipotezi gereğince bunlar doğru cevap verir ve 3. kural $S$ için cevabın doğru olduğunu gösterir. Her adımda doğru yapılan literallerin kümesi, o adımda silinen tümceleri sağlar. Bu da ikinci iddiayı verir.
:::

## Bir çalışma

@fig:bool-opening içindeki altı tümceyi alın:
$$ p \vee q, \quad \neg p \vee r, \quad \neg p \vee \neg r, \quad \neg q \vee s, \quad \neg q \vee \neg s \vee r, \quad q \vee \neg r \vee s. $$
Birim tümce yoktur ve her değişken hem pozitif hem negatif biçimde bulunur, bu yüzden hiçbir literal saf değildir. $p$ üzerinde ayırın. $p$ doğruyken ilk tümce gider ve sonraki ikisi $r$ ve $\neg r$ olur. Birim yayılımı $r$'yi doğru yapar ve $\neg r$ boş tümce olur: bu dal başarısız olur. $p$ yanlışken ilk tümce $q$ birim tümcesi olur ve sonraki ikisi gider. Birim yayılımı $q$'yu doğru yapar ve geriye $s$ ile $\neg s \vee r$ tümceleri kalır. $s$'yi doğru yapar, geriye $r$ kalır, sonra $r$'yi doğru yapar ve hiç tümce kalmaz. Cevap “sağlanabilir”dir, $p = 0$ ve $q = r = s = 1$ ile. Bu çalışma bir tahmin yapar ve DPLL'yi 3 kez çağırır.

examples/F2/sat programı @alg:bool-dpll algoritmasını izler. Tümceleri tam sayı literallerinden oluşan dilimler olarak tutar ve `v` şimdiye kadar verilen değerleri kaydeder. `assign(c, l, v)`, $S|_\ell$ kümesini hesaplar ve `v` içinde $\ell$'yi doğru yapar.

```go file=examples/F2/sat/dpll.go region=dpll
st.Calls++
for {
    if len(c) == 0 {
        return true // no clause is left: each clause is satisfied
    }
    l, ok := Lit(0), false
    for _, cl := range c {
        if len(cl) == 0 {
            return false // an empty clause: this branch fails
        }
        if len(cl) == 1 {
            l, ok = cl[0], true // a unit clause
        }
    }
    if !ok {
        l, ok = pure(c)
    }
    if !ok {
        break
    }
    c = assign(c, l, v) // unit propagation, or a pure literal
}
l := c[0][0] // split on a literal of the first clause
w := append([]int{}, v...)
if dpll(assign(c, l, w), w, st) {
    copy(v, w)
    return true
}
return dpll(assign(c, -l, v), v, st)
```

Paketin testleri, en çok 12 değişkenli rastgele formüllerde DPLL'yi examples/F2/formula içindeki doğruluk tablosuyla karşılaştırır. DPLL'yi @alg:bool-cnf algoritmasının CNF'si üzerinde ve Tseitin dönüşümü üzerinde çalıştırırlar. Ayrıca Horn formüllerinde işaretleme algoritmasını DPLL ile karşılaştırırlar.

## Zor girdiler

Güvercin yuvası ilkesi, her yuvada en çok bir güvercin olacak şekilde $n + 1$ güvercinin $n$ yuvaya sığmadığını söyler (@cor:card-pigeonhole). “$i$ güvercini $j$ yuvasında oturuyor” için bir $x_{ij}$ değişkeniyle, CNF olarak bu, şu tümcelerin $P_n$ kümesidir:
$$ x_{i1} \vee \dots \vee x_{in} \quad (1 \leq i \leq n + 1), \qquad \neg x_{ij} \vee \neg x_{kj} \quad (1 \leq j \leq n, \ 1 \leq i < k \leq n + 1). $$
İlk tümceler her güvercini bir yuvaya koyar, ikinciler iki güvercinin aynı yuvada olmasını engeller. $P_n$ sağlanamazdır ve $n(n + 1)$ değişkeni vardır. $P_n$ üzerinde yukarıdaki program $n \leq 8$ için $2 \cdot n! - 1$ çağrı yapar ve süresi de aynı biçimde büyür (@fig:bool-pigeonhole). $n = 8$ için 80 639 çağrı yapar.

::: figure fig:bool-pigeonhole {fig=f2-bool-pigeonhole width=0.5}
$n$ 1'den 8'e giderken güvercin yuvası formülleri $P_n$ üzerinde DPLL'nin çağrı sayısı, logaritmik ölçekte, examples/F2/sat ile ölçülmüştür. Sayılar $2 \cdot n! - 1$ değerleridir: 1, 3, 11, 47, 239, 1439, 10 079 ve 80 639. Süre, $n \leq 2$ için mikrosaniyelerden $n = 8$ için 7 saniyeye çıkar.
:::

Bu, literal seçimimizin bir zayıflığı değildir. A. Haken 1985'te, iki tümceyi birleştiren bir kural olan çözümleme ile $P_n$'nin her çürütmesinin $n$'ye göre üstel sayıda adım içerdiğini ispatladı [@haken1985]. DPLL'nin sağlanamaz bir çalışması, hemen hemen aynı büyüklükte bir çözümleme çürütmesine dönüştürülebilir. Bu yüzden ayırmaların sırası ne olursa olsun, $P_n$ üzerindeki her DPLL çalışması üstel zaman alır.

Modern çözücüler DPLL'ye şunları ekler: başarısız her daldan yeni tümceler öğrenmek, sıradaki değişkeni seçmek için kurallar ve yeniden başlatmalar. Donanım ve yazılım denetiminden gelen pek çok büyük girdiyi çözerler, ama güvercin yuvası formülleri onlar için zor kalır.

::: check chk:bool-dpll
1. $S = \{p \vee q, \ \neg p \vee r, \ \neg q \vee \neg r\}$ için $S|_p$ kümesini hesaplayın.
2. $\{p \vee \neg q, \ \neg q \vee r, \ q \vee \neg r\}$ kümesinde hangi literaller saftır?
3. $P_2$'nin kaç tümcesi vardır?
:::

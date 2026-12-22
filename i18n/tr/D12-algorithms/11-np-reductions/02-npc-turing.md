---
title: Turing makineleri ve polinom zaman
source: content/D12-algorithms/11-np-reductions/02-npc-turing.md
source_hash: "296d9f5a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tek şeritli makine

Bölüm 1'deki kelime RAM, gerçek programların adımlarını iyi sayar. Alt sınırlar ve bu bölümün sınıfları için, üzerinde akıl yürütmesi daha kolay olan daha basit bir model uygundur. A. M. Turing bu modeli 1936'da ortaya koydu [@turing1937].

::: definition def:npc-turing-machine (Turing makinesi)
Bir **Turing makinesi** (Turing machine) $M$'nin sonlu bir $Q$ durumlar kümesi ve $0$, $1$ ile boşluk simgesini ($\sqcup$) içeren sonlu bir $\Gamma$ şerit alfabesi vardır. $Q$ kümesi bir $q_0$ başlangıç durumu, bir $q_{\mathrm{acc}}$ kabul durumu ve bir $q_{\mathrm{rej}}$ ret durumu içerir. Makinenin bir geçiş fonksiyonu vardır:
$$
\delta: (Q \setminus \{q_{\mathrm{acc}}, q_{\mathrm{rej}}\}) \times \Gamma \to Q \times \Gamma \times \{\mathrm{L}, \mathrm{R}\} .
$$
Şerit, $0, 1, 2, \dots$ numaralı hücrelerden oluşan bir sıradır. Başlangıçta $x$ girdisi $0, \dots, |x| - 1$ hücrelerindedir, diğer bütün hücrelerde $\sqcup$ vardır, kafa 0 numaralı hücrededir ve durum $q_0$'dır. $\delta(q, a) = (q', b, D)$ olan bir adımda, $a$ kafanın altındaki simge olmak üzere, makine $b$ yazar, kafayı bir hücre sola ya da sağa kaydırır ve $q'$ durumuna geçer. 0 numaralı hücrede sola hareket, kafayı 0 numaralı hücrede tutar. Makine $q_{\mathrm{acc}}$ ya da $q_{\mathrm{rej}}$ durumuna girdiğinde durur ve bunlardan ilkinde $x$'i kabul eder.
:::

::: lean def:npc-turing-machine
:::

Konfigürasyon; durumdan, şeridin içeriğinden ve kafanın yerinden oluşur. Her adım konfigürasyonu tek bir yerde değiştirir ve $x$ üzerindeki çalışma, başlangıçtan itibaren konfigürasyonların dizisidir. Makine deterministiktir: her konfigürasyonun en çok bir ardılı vardır. Bir makine her girdide durur, $L$'nin dizgilerini ve yalnızca onları kabul ederse $L$'ye karar verir. Makinenin $x$ üzerindeki süresi çalışmasındaki adım sayısıdır ve çalışma süresi şudur:
$$
t_M(n) = \max \{ \text{şu makinenin süresi: } M \text{, şu girdide: } x : |x| = n \} .
$$
Go dilindeki `Run` fonksiyonu adımları yürütür. $\delta$'yı bir sözlük (map) olarak saklar ve sözlükte karşılığı olmayan bir $(q, a)$ ikilisi makineyi $q_{\mathrm{rej}}$ durumuna gönderir.

::: algorithm alg:npc-turing-run (Bir Turing makinesini çalıştırmak)
Girdi: bir $M$ makinesi, bir $x$ dizgisi ve bir $T$ sınırı.

1. $x$'i şeride yazın; $q = q_0$, kafa için $h = 0$ ve $s = 0$ olsun
2. $s < T$ olduğu sürece:
3. $\quad$ $q = q_{\mathrm{acc}}$ ya da $q = q_{\mathrm{rej}}$ ise: cevabı ve $s$'yi döndürün
4. $\quad$ $\delta(q, \text{şerit}[h]) = (q', b, D)$ olsun; $h$ konumuna $b$ yazın, $h$'yi $D$ yönünde kaydırın, $q = q'$ ve $s = s + 1$ olsun
5. “durmadı” döndürün
:::

```go file=examples/D12/np/turing.go region=turing-run
tape := []byte(input)
if len(tape) == 0 {
    tape = []byte{'_'}
}
state, head := m.Start, 0
for steps < limit {
    if state == m.Accept || state == m.Reject {
        return state == m.Accept, true, steps
    }
    a, ok := m.Delta[Key{state, tape[head]}]
    if !ok {
        return false, true, steps
    }
    tape[head] = a.Write
    head += a.Move
    if head < 0 {
        head = 0 // the head stays at the left end
    }
    if head == len(tape) {
        tape = append(tape, '_') // the tape grows to the right with blanks
    }
    state = a.State
    steps++
}
```

::: example ex:npc-palindromes (Palindromlar için bir makine)
Palindrom, 1001 gibi her iki yönde de aynı okunan dizgidir. @fig:npc-turing ile gösterilen makine $\{0, 1\}$ üzerindeki palindromlara karar verir. $s$ durumunda ilk $c$ simgesini okur, onu $\sqcup$ ile değiştirir ve $c$'yi hatırlayan $r_c$ durumuna geçer. $r_c$ durumunda ilk boşluğa kadar sağa koşar ve $c_c$ durumunda bir adım geri döner. Son simge $c$ değilse hareket yoktur ve makine reddeder. Aksi hâlde son simgeyi siler, $b$ durumunda ilk boşluğa kadar sola koşar ve bir hücre sağda yeniden başlar. Uzunluğu $n$ olan bir girdide her tur en çok $n + 2$ adım tutar ve iki simgeyi siler. En kötü durum olan palindrom, tam olarak $(n + 1)(n + 2)/2$ adım alır. `Palindromes` testleri bunu $n \le 12$ olan bütün dizgiler için kontrol eder.
:::

::: figure fig:npc-turing {fig=d12-npc-turing width=1.0}
Solda: palindrom makinesinin 1001 üzerinde 3 adım sonraki şeridi. İlk 1 silinmiştir ve kafa $r_1$ durumunda dördüncü hücrededir. Sağda: hareket tablosu. Tablonun bir elemanı yeni durumu, yazılan simgeyi ve hareketi verir; “$-$” reddetmek demektir. Vurgu renginde olan eleman bir sonraki harekettir.
:::

Birden çok şeritli bir makine, polinom zamanda daha fazla probleme karar vermez. J. Hartmanis ve R. E. Stearns, $t(n) \ge n$ süresinde çalışan $k$ şeritli bir makinenin, $O(t(n)^2)$ sürede tek şeritli bir makineyle benzetilebileceğini gösterdi [@hartmanis1965]. Bunun ispatı @exr:npc-one-tape alıştırmasında isteniyor. Palindromlar, bir miktar kaybın gerekli olduğunu gösterir. İki şeritli bir makine girdiyi kopyalar ve onu geriye doğru $O(n)$ adımda karşılaştırır. F. C. Hennie, palindromlar için her tek şeritli makinenin $\Omega(n^2)$ adıma ihtiyaç duyduğunu ispatladı [@hennie1965].

Kelime RAM de polinom bir kayıpla benzetilir. Taslak şöyledir: birkaç şeritli bir makine, RAM'in belleğini tek bir şeritte (adres, içerik) ikililerinin listesi olarak saklar. RAM'in bir adımı işlenenlerini listede arar, $O(\log n)$ bitlik sayılar üzerinde hesap yapar ve sonucu yazar. $T$ adımdan sonra listede en çok $T$ ikili vardır. Bu yüzden RAM'in her adımı, bir $q$ polinomu için makinenin en çok $q(T + n)$ adımına, bütün çalışma ise en çok $T q(T + n)$ adıma mal olur. Bir Turing makinesi de bir programdır, bu yüzden iki model polinom zamanda aynı problemleri çözer.

## P sınıfı

::: definition def:npc-class-p (Polinom zaman ve P sınıfı)
Bir sabit $k$ için $t_M(n) = O(n^k)$ ise makine **polinom zaman**da (polynomial time) çalışır. Bir Turing makinesinin polinom zamanda karar verdiği karar problemlerinin kümesine **P sınıfı** (class P) denir.
:::

::: lean def:npc-class-p
:::

Yukarıdaki benzetimlere göre P, birden çok şeritli makineler için ve $O(\log n)$ bitlik kelimeli kelime RAM için aynı kalır. @prop:npc-encodings gereğince P, polinom ilişkili kodlamalar arasındaki seçime bağlı değildir. A. Cobham 1965'te polinom zamanda hesaplanabilen fonksiyonların uygulanabilir olanlar sayılmasını önerdi ve bu sınıfın modele bağlı olmadığını savundu [@cobham1965]. Aynı yıl J. Edmonds, süresi girdinin büyüklüğünün bir polinomuyla sınırlı olan bir algoritmaya iyi dedi ve genel çizgelerde eşlemeler için bu türden bir algoritma verdi [@edmonds1965]. Cobham ve Edmonds'ın tezi, uygulamada çözülebilen problemleri P ile özdeşleştirir.

Bu tez bir teorem değil, kaba bir kuraldır. $n^{100}$ adımlık bir algoritma P içindedir ve işe yaramaz. $1.0001^n$ adımlık bir algoritma üsteldir ve $2 \le n \le 10^5$ için $n^5$ adımlık bir algoritmadan daha hızlıdır. Yine de kural, model ve kodlama değişse de yerinden oynamayan bir çizgi çizer.

Bu cildin birçok problemi, karar biçimleriyle P içindedir. Ağırlığı en çok $w$ olan bir en kısa yolun var olup olmadığı, $O(nm)$ adım alan @alg:gra-bellman-ford algoritmasıyla anlaşılır. Değeri en az $v$ olan bir akışın var olup olmadığı @thm:flw-edmonds-karp gereğince $O(nm^2)$ adımda anlaşılır. Uzunluğu en az $\ell$ olan bir ortak alt dizinin var olup olmadığı @alg:dyp-lcs algoritmasıyla $O(|x| |y|)$ adımda anlaşılır. Girdideki sayılar ikili düzende yazılır ve her işlem kelime RAM'in bir adımıdır, bu yüzden bu sınırlar girdinin büyüklüğüne göre polinomdur. @thm:dyp-knapsack içindeki sırt çantası tablosu ise, @sec:npc-problems kısmında açıklandığı gibi, polinom değildir.

::: check chk:npc-turing
1. Palindrom makinesini 010 ve 0110 üzerinde çalıştırın ve adımları sayın.
2. Makineyi, $k \ge 0$ için $0^k 1^k$ biçimindeki dizgileri kabul edecek şekilde değiştirin. Kaç adım alır?
3. “$G$ çizgesinde $s$'den $t$'ye bir yol var mı?” problemi P içinde midir? Bir algoritma söyleyin.
:::

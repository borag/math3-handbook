---
title: Çekirdek bitler
source: content/C9-cryptography/02-pseudorandomness/03-owfn-hard-core.md
source_hash: "8ea1d725"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$p$, tek sayı olan bir asal ve $g$ onun bir ilkel kökü olsun. $x \mapsto g^x \bmod p$ fonksiyonunun tek yönlü olduğuna inanılıyor. Yine de $x$'in en düşük biti herkese açıktır: $x$ ancak ve ancak $g^x$ bir kare ise çift sayıdır ve buna Euler ölçütü karar verir. Demek ki $x$'in bazı bitleri sızar. $x$ hakkında bir şeyin gizli kalması gerekir, yoksa $x$ bulunabilirdi. Bu hangi bittir?

::: definition def:owfn-hard-core (Çekirdek bit)
$f$ bir fonksiyon ve $b : \{0, 1\}^* \to \{0, 1\}$ bir bit olsun; ikisi de polinom zamanlı deterministik algoritmalarla hesaplansın. $\mathcal{C}$, $x \leftarrow \{0, 1\}^\lambda$ çeker. $\mathcal{A}$ saldırganı $1^\lambda$ ile $f(x)$'i görür ve bir bit döndürür. Bu bit $b(x)$ ise kazanır. Avantajı $\lvert \Pr[\mathcal{A}(1^\lambda, f(x)) = b(x)] - \frac12 \rvert$'dir. Bu avantaj her verimli $\mathcal{A}$ için ihmal edilebilirse, $b$ fonksiyonuna $f$'nin bir **çekirdek bit**i (hard-core bit) ya da çekirdek yüklemi denir.
:::

$x$'in ilk biti çekirdek bit olmayabilir (@exr:owfn-first-bit). Goldreich ve Levin, herkese açık rastgele bir $r$ kelimesi karşılığında, her tek yönlü fonksiyon için işe yarayan bir bit buldu. $x, r \in \{0, 1\}^n$ için şöyle tanımlayalım:
$$ \langle x, r \rangle = x_1 r_1 + x_2 r_2 + \cdots + x_n r_n \bmod 2 , $$ {#eq:owfn-inner}
Bu, $r$'de 1 olan yerlerdeki $x$ bitlerinin xor'udur.

Bir saldırganın $\langle x, r \rangle$ değerini $f(x)$ ve $r$'den hesapladığını varsayalım. $x$'i sabit tutalım ve saldırgana $x$ için bir kâhin diyelim: bir $r$ sorusu, $\langle x, r \rangle$ olması gereken bir cevap alır. $e_i$, yalnızca $i$ yerinde 1 olan kelime olsun.

- Kâhin her zaman haklıysa, $e_1, \ldots, e_n$ soruları $x_1, \ldots, x_n$ bitlerini verir.
- $r$ kelimelerinin $\%90$'ı için haklıysa, $e_i$ sorusu kötü olanlardan biri olabilir. Rastgele bir $r$ için $r$'yi ve $r \oplus e_i$'yi sorun. Her iki kelime de düzgün dağılımlıdır ve $\langle x, r \rangle \oplus \langle x, r \oplus e_i \rangle = x_i$ olur. Cevapların xor'u en az $0.8$ olasılıkla doğrudur ve bir çoğunluk oyu $x_i$'yi bulur (@exr:owfn-inner-loop).
- Kelimelerin $\frac12 + \varepsilon$ kadarı için haklıysa, iki cevap fazla gelir: bunlardan biri $1 - 2\varepsilon$ olasılıkla yanlış olabilir ve $\varepsilon \le 1/4$ için oy hiçbir şey söylemez.

Çıkış yolu, yalnızca $r \oplus e_i$'yi sormak ve $\langle x, r \rangle$ değerini *tahmin etmektir*. Birçok $r$ kelimesinin her biri için ayrı ayrı tahmin yapsaydık, tahminler ancak minicik bir olasılıkla doğru olurdu. Bu yüzden az sayıda kelimeden çok sayıda kelime üretiriz. $\ell$ tane $r_1, \ldots, r_\ell$ kelimesi çekin ve onların $\ell$ çarpımını tahmin edin. Boş olmayan bir $J \subseteq \{1, \ldots, \ell\}$ kümesi için $r_J$, $j \in J$ olan $r_j$'lerin xor'u olsun. O zaman şu geçerlidir:
$$ \langle x, r_J \rangle = \bigoplus_{j \in J} \langle x, r_j \rangle , $$ {#eq:owfn-linear}
Demek ki $\ell$ doğru tahmin $2^\ell - 1$ doğru çarpım verir. $r_J$ kelimeleri bağımsız değildir, ama ikişerli bağımsızdır ve Chebyshev eşitsizliği daha fazlasını gerektirmez. Yalnızca $2^\ell$ tahmin vardır; bu polinom bir sayıdır, bu yüzden hepsini deneriz.

::: algorithm alg:owfn-goldreich-levin (Goldreich ve Levin'in kod çözücüsü)
Girdi: gizli bir $x \in \{0, 1\}^n$ için $y = f(x)$, bir $\ell \ge 1$ sayısı ve $\langle x, r \rangle$ değerini $r$'den tahmin eden bir $\mathcal{O}$ kâhini.

1. $r_1, \ldots, r_\ell \leftarrow \{0, 1\}^n$ kelimelerini bağımsız olarak çekin
2. boş olmayan her $J \subseteq \{1, \ldots, \ell\}$ ve her $i$ için: $a_{J,i} \gets \mathcal{O}(r_J \oplus e_i)$
3. her $\sigma \in \{0, 1\}^\ell$ için:
4. $\quad$ her $J$ için: $\sigma_J \gets \bigoplus_{j \in J} \sigma_j$
5. $\quad$ $i = 1, \ldots, n$ için: $z_i \gets$ bütün $J$'ler üzerinden $\sigma_J \oplus a_{J,i}$ bitlerinin çoğunluğu
6. $\quad$ $f(z) = y$ ise $z$'yi döndürün
7. başarısızlık döndürün
:::

Bir bit için oy sayısı $2^\ell - 1$'dir; bu bir tek sayıdır, bu yüzden eşitlik olmaz.

::: theorem thm:owfn-goldreich-levin (Goldreich ve Levin)
$f$ polinom zamanlı deterministik bir algoritmayla hesaplansın.

1. $n \ge 1$ ve $0 < \varepsilon \le \frac12$ olsun ve $\mathcal{A}$, bağımsız $x, r \leftarrow \{0, 1\}^n$ için şunu sağlayan bir algoritma olsun:
$$ \Pr[\mathcal{A}(f(x), r) = \langle x, r \rangle] \ge \tfrac12 + \varepsilon $$ {#eq:owfn-gl-oracle}
$\ell = \lceil \log_2(2n/\varepsilon^2 + 1) \rceil$ diyelim. O zaman @alg:owfn-goldreich-levin, $r \mapsto \mathcal{A}(y, r)$ kâhini ve $x \leftarrow \{0, 1\}^n$ için $y = f(x)$ girdisiyle, en az $\varepsilon/2$ olasılıkla $y$'nin bir ters görüntüsünü döndürür. Kâhine $n(2^\ell - 1)$ soru sorar ve en çok $2^\ell$ kelimeyi test eder; burada $2^\ell < 4n/\varepsilon^2 + 2$.
2. $f$ tek yönlü bir fonksiyonsa, $\lvert x \rvert = \lvert r \rvert$ olmak üzere $g(x, r) = (f(x), r)$ de tek yönlü bir fonksiyondur ve $\langle x, r \rangle$, $g$'nin bir çekirdek bitidir. $f$ tek yönlü bir permütasyonsa $g$ de öyledir.
:::

::: proof
Madde 1'in planı:

1. kâhinin iyi olduğu çok sayıda $x$ bulmak;
2. böyle bir $x$ ve doğru $\sigma$ tahmini için, bir bitin oylamasının yanlış olma olasılığını sınırlamak;
3. bu olasılıkları bitler üzerinden toplamak.

*Adım 1.* @pit:secd-average, $x$ örneklerine uygulandığında, $x$ kelimelerinin en az $\varepsilon$ oranındaki bir kısmının $\Pr[\mathcal{A}(f(x), r) = \langle x, r \rangle] \ge \frac12 + \frac{\varepsilon}{2}$ eşitsizliğini sağladığını verir; buradaki olasılık $r$ ve $\mathcal{A}$'nın rastgele seçimleri üzerindendir. Böyle bir $x$'i sabit tutalım.

*Adım 2.* $m = 2^\ell - 1$ olsun, böylece $m \ge 2n/\varepsilon^2$ olur. Döngüdeki $\sigma$ kelimelerinden biri bütün $j$'ler için $\sigma_j = \langle x, r_j \rangle$ eşitliğini sağlar. Bu $\sigma$'ya bakalım. @eq:owfn-linear gereğince bütün $J$'ler için $\sigma_J = \langle x, r_J \rangle$ olur. $i$'yi sabit tutalım. $J$'nin oyu ancak ve ancak $\mathcal{O}(r_J \oplus e_i) = \langle x, r_J \oplus e_i \rangle$ ise doğrudur, çünkü $\langle x, r_J \rangle \oplus \langle x, r_J \oplus e_i \rangle = x_i$'dir. $J$'nin oyu yanlışsa $V_J = 1$, değilse $V_J = 0$ olsun.

Her $r_J$ düzgün dağılımlıdır, bu yüzden $\mathbb{E}[V_J] \le \frac12 - \frac{\varepsilon}{2}$ olur. Şimdi $J \ne J'$ olsun. Gerekirse iki kümenin yerleri değiştirilince, $J'$ içinde olup $J$ içinde olmayan bir $j$ vardır. $r_j$ dışındaki bütün örnekleri sabit tutalım. O zaman $r_J$ sabittir, $r_{J'}$ ise hâlâ düzgün dağılımlıdır. Demek ki $r_J$ ile $r_{J'}$ bağımsızdır. Kâhin her soru için yeni rastgele seçimler kullanır, bu yüzden $V_J$ ile $V_{J'}$ de bağımsızdır.

$V = \sum_J V_J$ olsun. İkişerli bağımsız değişkenlerin toplamının varyansı, varyanslarının toplamıdır ve değerleri 0 ve 1 olan bir değişkenin varyansı en çok $\frac14$'tür. Bu yüzden $\operatorname{Var}(V) \le m/4$ olur. Çoğunluk yalnızca $V \ge m/2$ ise, yani $V$ beklenen değerini en az $m\varepsilon/2$ kadar aşıyorsa yanlış olur. Chebyshev eşitsizliği (@thm:chebyshev-inequality) gereğince bunun olasılığı en çok şudur:
$$ \frac{m/4}{(m\varepsilon/2)^2} = \frac{1}{m\varepsilon^2} \le \frac{1}{2n} . $$ {#eq:owfn-gl-bit}

*Adım 3.* Birleşim sınırı (@thm:union-bound) gereğince bütün $n$ bit en az $\frac12$ olasılıkla doğrudur. O zaman bu $\sigma$ için $z = x$ olur. Algoritma $x$'i döndürür ya da $y$'nin başka bir ters görüntüsüyle daha önce durur. Adım 1 ile birlikte, en az $\varepsilon \cdot \frac12$ olasılıkla başarılı olur. $2^\ell$ üzerindeki sınır $\ell < \log_2(2n/\varepsilon^2 + 1) + 1$ eşitsizliğinden çıkar.

*Madde 2.* $g$ için bir ters çevirici, $f$'nin tersini aynı olasılıkla bulur: $y$'yi alır, $r$'yi çeker ve $(y, r)$'nin bir ters görüntüsünü sorar. Şimdi verimli bir $\mathcal{A}$, $\langle x, r \rangle$ değerini ihmal edilebilir olmayan bir avantajla tahmin etsin. O zaman bir $c$ için avantaj, sonsuz çoklukta $\lambda$'da en az $\lambda^{-c}$'dir. Bunların sonsuz çoklukta olanı için işaret aynıdır, bu yüzden $\mathcal{A}$ ya da onun değillemesi, $\varepsilon = \lambda^{-c}$ ve $n = \lambda$ ile @eq:owfn-gl-oracle eşitsizliğini sağlar. Bu değerlerle madde 1 verimli bir algoritmadır ve sonsuz çoklukta $\lambda$ için $f$'nin tersini en az $\lambda^{-c}/2$ olasılıkla bulur. Bu, $f$'nin tek yönlü olmasıyla çelişir. Son iddia geçerlidir, çünkü $f$ birebir örten olduğunda $g$ de öyledir.
:::

İspat, tahminin bedelini olasılıkla değil zamanla öder: yanlış bir $\sigma$ yanlış bir $z$ verir ve $f(z) = y$ testi onu eler. Avantajdaki kayıp yalnızca 2 çarpanıdır; maliyet ise $n^2/\varepsilon^2$ mertebesinde $\mathcal{A}$ çalıştırması, bunun yanında en çok $2^\ell$ $f$ çalıştırması ve oyların sayımıdır.

::: example ex:owfn-goldreich-levin (Sekiz bit ve $\%80$ haklı bir kâhin)
$x = 10110010$ gizli olsun ve kâhin, 256 $r$ kelimesinin bir özet fonksiyonuyla dağıtılmış 51 tanesinde yanılsın. Kelimelerin $205/256 = 0.801$ oranındaki kısmı için haklıdır; bu $\frac12 + 0.301$'dir. $\ell = 6$ örnekle her bit için 63 oy vardır. @eq:owfn-gl-bit içindeki gibi, $\varepsilon/2$ yerine $0.301$ koyunca, bir oylama en çok $1/(4 \cdot 63 \cdot 0.301^2) = 0.044$ olasılıkla, sekiz oylamadan en az biri de en çok $0.351$ olasılıkla başarısız olur. `examples/C9/prng` programının çalıştırılmasında doğru tahmin sekiz bitin her biri için 48 ile 54 arası doğru oy alır ve kelime bulunur. @fig:owfn-goldreich-levin bu bitlerden birinin oylarını gösterir.
:::

::: figure fig:owfn-goldreich-levin {fig=c9-owfn-goldreich-levin width=0.92}
$x = 10110010$ kelimesinin soldan dördüncü biti için, doğru $\sigma$ tahminiyle, altı örneğin boş olmayan her $J$ kümesine bir tane düşen 63 oy. Bit 1'dir.
:::

Programda bir kelime bir tam sayıdır, bir $J$ kümesi, bitleri $j \in J$ olan tam sayıdır ve `Dot`, @eq:owfn-inner ile verilen çarpımdır. Testler 16 bitlik 100 gizli kelimeyi, cevaplarının $\%20$'sinde yalan söyleyen bir kâhinden, 7 örnekle geri bulur.

```go file=examples/C9/prng/prng.go region=decode
// Decode looks for a word x of n bits that passes check. The oracle guesses
// Dot(x, r) for a word r, and it is right for more than half of the words r.
// sample holds l random words. It returns false when no candidate passes.
func Decode(n int, sample []uint32, oracle func(r uint32) int, check func(x uint32) bool) (uint32, bool) {
    l := len(sample)
    point := make([]uint32, 1<<l) // point[J] is the sum of the samples in J
    for J := 1; J < 1<<l; J++ {
        low := bits.TrailingZeros(uint(J))
        point[J] = point[J&(J-1)] ^ sample[low]
    }
    answer := make([]uint32, 1<<l) // bit i of answer[J]: the oracle at point[J] + e_i
    for J := 1; J < 1<<l; J++ {
        for i := 0; i < n; i++ {
            answer[J] |= uint32(oracle(point[J]^1<<i)) << i
        }
    }
    for s := uint32(0); s < 1<<l; s++ { // bit j of s: the guess for Dot(x, sample[j])
        x := uint32(0)
        for i := 0; i < n; i++ {
            ones := 0
            for J := 1; J < 1<<l; J++ {
                ones += Dot(s, uint32(J)) ^ int(answer[J]>>i&1)
            }
            if 2*ones > 1<<l-1 {
                x |= 1 << i
            }
        }
        if check(x) {
            return x, true
        }
    }
    return 0, false
}
```

::: pitfall pit:owfn-fixed-bit (Herkese açık kelime önermenin bir parçasıdır)
Teorem, $x$'in sabit bir bitinin gizli olduğunu söylemez. Tek yönlü fonksiyonlar varsa, öyle bir tane de vardır ki değeri, girdisinin bir $x \in \{0, 1\}^n$ parçasının her bir $x_i$ bitini $1/(2n)$ avantajla ele verir (@exr:owfn-first-bit). Teorem, bitlerin rastgele bir yarısının xor'unun, saldırgan hangi bitlerin girdiğini bildiğinde bile gizli olduğunu söyler.
:::

::: check chk:owfn-hard-core
1. $f(x) = x_1 x_2 \cdots x_{\lambda - 1}$, $x$'in son bitini atsın. $b(x) = x_\lambda$'nın bir çekirdek bit olduğunu gösterin. $f$ tek yönlü müdür?
2. $n = 256$ ve $\varepsilon = 0.01$ için @thm:owfn-goldreich-levin kaç örnek ($\ell$) ve bir bit için kaç oy kullanır?
3. $r_1$, $r_2$ ve $r_1 \oplus r_2$ bağımsız mıdır? İkişerli bağımsız mıdır?
:::

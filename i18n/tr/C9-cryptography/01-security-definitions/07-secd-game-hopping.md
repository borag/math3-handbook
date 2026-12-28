---
title: Oyunlar arasında geçiş
source: content/C9-cryptography/01-security-definitions/07-secd-game-hopping.md
source_hash: "83fe8517"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir meydan okuyanın $\lambda$ bitlik $q$ farklı rastgele kelime göndermesi gerekir, ama tembeldir ve onları bağımsız olarak çeker. Saldırgan bunu fark eder mi? Yalnızca bir kelime iki kez geldiğinde. O ana kadar iki meydan okuyan aynı şeyi yapar. Sıradaki lemma bu gözlemi bir sınıra dönüştürür.

::: lemma lem:secd-difference (Fark lemması)
$A$, $B$ ve $F$, aynı olasılık uzayında $A \setminus F = B \setminus F$ koşulunu sağlayan olaylar olsun. O zaman $\lvert \Pr[A] - \Pr[B] \rvert \le \Pr[F]$ olur.
:::

İspat @exr:secd-difference alıştırmasındadır. Kullanımda $A$ ve $B$, $\mathcal{A}$'nın iki oyunda 1 cevabını verdiği olaylardır. İki oyun aynı rastgele seçimlerle çalışır ve kötü olay $F$ gerçekleşmediği sürece aynı biçimde davranır.

::: example ex:secd-repeats (Farklı kelimeler ve bağımsız kelimeler)
Oyun 0'da meydan okuyan, $\lambda$ bitlik $q$ bağımsız düzgün dağılımlı kelime çeker. Oyun 1'de aynısını yapar, ama bir kelime daha önceki bir kelimeyi tekrarladığında, kelime yeni olana kadar yeniden çeker. $F$, ilk çekilişlerde bir kelimenin tekrarlanması olayı olsun. $F$ dışında iki oyun da aynı kelimeleri gönderir. Bir çekiliş çifti için tekrar olasılığı $2^{-\lambda}$'dır ve $q(q - 1)/2$ çift vardır. Birleşim sınırı ve @lem:secd-difference, her saldırgan için şunu verir:
$$ \lvert \Pr[A] - \Pr[B] \rvert \le \Pr[F] \le \frac{q(q - 1)}{2^{\lambda + 1}} . $$ {#eq:secd-repeats}
$\lambda = 128$ ve $q = 2^{32}$ kelime için sınır yaklaşık $2^{-65}$'tir.
:::

Oyunlarla yapılan bir ispat, oyunların bir $\mathsf{G}_0, \ldots, \mathsf{G}_r$ listesidir. İlki tanımdaki oyundur ve sonuncusunda avantaj doğrudan okunabilir, çoğu zaman da 0'dır. Her adım üç türden birindendir. Aynı dağılımı başka bir biçimde yazar. Ya da bir şeyi yalnızca kötü bir $F$ olayının içinde değiştirir ve bedeli en çok $\Pr[F]$ olur. Ya da bir dağılımın yerine ondan ayırt edilemez bir dağılım koyar ve bedeli bir ayırt edicinin avantajı olur. Üçgen eşitsizliği bedelleri toplar.

Bu kısmın ikinci yöntemi zayıf bir saldırganı güçlü yapar. Bir algoritma evet ya da hayır cevabını verir ve $0.6$ olasılıkla haklıdır. Ona birçok kez sorun ve çoğunluğun cevabını alın.

::: theorem thm:secd-amplify (Çoğunluk oyuyla güçlendirme)
$x$, doğru cevabı $a \in \{0, 1\}$ olan sabit bir girdi, $\mathcal{D}$ de $\Pr[\mathcal{D}(x) = a] \ge \frac12 + \varepsilon$ koşulunu sağlayan olasılıksal bir algoritma olsun; burada $0 < \varepsilon \le \frac12$. $\mathcal{D}(x)$'i bağımsız rastgele seçimlerle $n$ kez çalıştırın. O zaman çalıştırmaların en çok yarısının $a$ döndürmesi olasılığı en çok şudur:
$$ e^{-2\varepsilon^2 n} . $$ {#eq:secd-amplify}
$0 < \delta < 1$ ve $n \ge \log(1/\delta) / (2\varepsilon^2)$ için bu değer en çok $\delta$'dır.
:::

::: proof
$i$ numaralı çalıştırma yanlışsa $Z_i = 1$, doğruysa $Z_i = 0$ olsun. $Z_i$'ler bağımsızdır, değerleri $[0, 1]$ içindedir ve toplamları $S$'nin beklenen değeri $\mathbb{E}[S] \le n(\frac12 - \varepsilon)$ eşitsizliğini sağlar. Çalıştırmaların en çok yarısı doğruysa $S \ge n/2$ ve dolayısıyla $S - \mathbb{E}[S] \ge \varepsilon n$ olur. Hoeffding eşitsizliği (@thm:hoeffding) bunun olasılığını $e^{-2(\varepsilon n)^2/n} = e^{-2\varepsilon^2 n}$ ile sınırlar. Son iddia, $e^{-2\varepsilon^2 n} \le \delta$ eşitsizliğini $n$ için çözer.
:::

::: algorithm alg:secd-majority (Çoğunluk oyu)
1. girdi: bir bit döndüren bir $\mathcal{D}$ algoritması, bir $x$ girdisi, bir $\varepsilon > 0$ sayısı ve bir $\delta$ hata sınırı
2. $n := \lceil \log(1/\delta)/(2\varepsilon^2) \rceil$ ve $s := 0$ olsun
3. $n$ kez tekrarlayın:
4. $\quad$ yeni rastgele seçimlerle $\mathcal{D}(x)$'i $s$'ye ekleyin
5. $2s > n$ ise 1, değilse 0 döndürün
:::

```go file=examples/C9/games/games.go region=majority
// Majority runs a guess n times and returns the answer of more than
// half of the runs, or 0 when there is a tie.
func Majority(guess func() int, n int) int {
    ones := 0
    for i := 0; i < n; i++ {
        ones += guess()
    }
    if 2*ones > n {
        return 1
    }
    return 0
}

// Runs returns the number of runs that Hoeffding's bound needs for an
// error of at most 2^-bits, when a guess is right with 1/2 + eps.
func Runs(eps float64, bits int) int {
    return int(math.Ceil(float64(bits) * math.Ln2 / (2 * eps * eps)))
}
```

::: example ex:secd-majority (Kaç çalıştırma)
$\varepsilon = 0.1$ ve $\delta = 2^{-40}$ olsun. O zaman $n \ge 40 \log 2 / 0.02 = 1386.3$ olur, bu yüzden 1387 çalıştırma yeterlidir. Bu durumda @eq:secd-amplify sınırı $8.97 \cdot 10^{-13}$'tür ve $2^{-40} = 9.09 \cdot 10^{-13}$ olur. 1387 çalıştırmayla kesin hata $2.6 \cdot 10^{-14}$'tür ve yeterli olan en küçük çalıştırma sayısı 1217'dir. @fig:secd-majority kesin hatayı sınırla karşılaştırır. Maliyet $1/\varepsilon^2$ ile, ama $1/\delta$'nın yalnızca logaritmasıyla büyür.
:::

::: figure fig:secd-majority {fig=c9-secd-majority width=0.86}
Bir çalıştırma $0.6$ olasılıkla doğru olduğunda, çoğunluk oyunun hatası, çalıştırmaların tek sayı olan $n$ sayısına göre. Hatanın ölçeği logaritmiktir. Düz çizgi, $n = 1387$'de $2^{-40}$ değerine ulaşan $e^{-n/50}$ Hoeffding sınırıdır. Kesin hata onun altında kalır.
:::

Bir $p$ polinomu için $\varepsilon \ge 1/p(\lambda)$ ise, $\lambda\, p(\lambda)^2$ çalıştırma hatayı $e^{-2\lambda}$ sınırının altına indirir. Bu polinom zamandır ve tanımların ihmal edilebilir bir avantaj istemesinin nedenlerinden biridir.

::: pitfall pit:secd-average (Örnekler üzerinden ortalama)
@thm:secd-amplify sabit bir $x$ girdisinden söz eder. Bir oyundaki avantaj ise anahtarlar ve meydan okuyanın diğer seçimleri üzerinden bir ortalamadır. Anahtarların $2\varepsilon$ oranındaki bir kısmında her zaman haklı olan, geri kalanında yazı tura atan bir saldırgan $\frac12 + \varepsilon$ olasılıkla haklıdır. Tekrarlamak ona geri kalan kısımda yardım etmez. Doğru kalan şudur: örneklerin en az $\varepsilon$ oranındaki bir kısmında başarı en az $\frac12 + \frac{\varepsilon}{2}$'dir. Örnek yeniden sorulabiliyorsa, oylama bunlarda işe yarar. Bunu görmek için bu orana $g$ diyelim. O zaman $\frac12 + \varepsilon \le g + (1 - g)(\frac12 + \frac{\varepsilon}{2})$ olur ve $\varepsilon < 1$ için bu, $g \ge \varepsilon/(1 - \varepsilon) \ge \varepsilon$ verir.
:::

::: check chk:secd-game-hopping
1. @ex:secd-repeats içinde $\lambda = 64$ ve $q = 2^{32}$ olsun. Sınır ne verir ve bir işe yarar mı?
2. Bir ispatta beş oyun var. Dört adımın bedelleri $2^{-80}$, $0$, $2^{-80}$ ve $2^{-79}$. İlk oyunla son oyunun farkını sınırlayın.
3. @thm:secd-amplify içindeki çalıştırma sayısı, $\varepsilon$ 10'a bölündüğünde nasıl değişir, $\delta$'nın karesi alındığında nasıl değişir?
:::

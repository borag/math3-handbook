---
title: Özet
source: content/F5-computability/02-turing-machines/summary.md
source_hash: "31e42992"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Turing, kurala göre hesap yapan bir kişiyi çözümleyerek sonlu sayıda simgeye, sonlu sayıda zihin durumuna, sınırlı bir görüşe, her seferinde tek bir değişikliğe ve sınırlı hareketlere indirgedi (@sec:turm-analysis, @fig:turm-machine). Geriye sonlu bir tablosu, sonsuz bir şeridi ve tek bir kafası olan bir makine kalır.
- Bir Turing makinesinin boşluk $\sqcup$ içeren bir şerit alfabesi, sonlu bir durum kümesi ve $\delta(q, a) = (b, D, p)$ biçiminde kısmi bir geçiş fonksiyonu vardır (@def:turm-machine). $u\,q\,v$ konfigürasyonu durumu, şeridi ve kafanın altındaki hücreyi verir. Bir çalışma, $\delta$'nın tanımsız olduğu yerde durur (@def:turm-configuration, @alg:turm-run). Bir makine, $1^{x_1} \sqcup \cdots \sqcup 1^{x_k}$ girdisi üzerindeki çalışması ancak ve ancak $f(x) \downarrow$ ise durup kafadan itibaren $1^{f(x)}$ bıraktığında ve geri kalan her yer boş olduğunda $f$'yi hesaplar (@def:turm-computable, @fig:turm-trace).
- Bir uzay-zaman diyagramı bir çalışmayı satır satır çizer (@fig:turm-opening, @fig:turm-copy). Succ, ikili düzende $1$ ekler ve bunu $2n + 2$ ya da $2n + 3$ adımda yapar (@eq:turm-succ, @prop:turm-binary-successor). Copy, $2(n + 1)^2$ adım alır. Pal ise palindromlara en çok $\frac{(n + 1)(n + 2)}{2} + 1$ adımda karar verir (@prop:turm-palindromes, @fig:turm-state-diagram).
- Tek yönlü bir şerit, iki simge ve birkaç şerit aynı fonksiyonları hesaplar (@thm:turm-one-way, @prop:turm-two-symbols, @def:turm-multitape). Tek bir şerit, $k$ şeridi izlerle simüle eder. $t$ adım için maliyeti $O((n + t)^2)$ adımdır (@alg:turm-multitape, @thm:turm-multitape, @fig:turm-multitape, @fig:turm-slowdown).
- Bir Turing makinesi, yazmaçları şeridinde birli gösterimde tutarak bir yazmaç programını çalıştırır. Bir yazmaç programı da, şeridi $d$ tabanında iki sayı olarak tutarak bir Turing makinesini çalıştırır (@thm:turm-simulates-regm, @thm:turm-regm-simulates, @fig:turm-regm-on-tape, @fig:turm-tape-as-numbers). Böylece Turing makineleri ve yazmaç makineleri aynı kısmi fonksiyonları hesaplar (@thm:turm-equivalence). Girdi ve çıktı kodlandığında iki yazmaç yeter (@prop:turm-two-counters).
- $\Sigma(n)$ ve $S(n)$, boş şerit üzerinde duran $n$ durumlu bir makinenin bırakabildiği en çok $1$ sayısı ile yapabildiği en çok adım sayısıdır (@def:turm-busy-beaver). Bütün $\bigl(4(n + 1)\bigr)^{2n}$ makine üzerinde yapılan bir arama alt sınırlar verir ve $\Sigma(3) = 6$, $S(3) = 21$ bulunur (@alg:turm-busy-beaver, @fig:turm-busy-beaver). Bölüm 6, $\Sigma$'nın hesaplanabilir olmadığını ispatlar.

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\sqcup$ | bir şeridin boşluk simgesi | @sec:turm-machine |
| $\Sigma(n)$ | $n$ durumlu bir makinenin durduğunda bıraktığı en büyük $1$ sayısı | @sec:turm-busy-beaver |
| $S(n)$ | $n$ durumlu bir makinenin durmadan önce yaptığı en çok adım sayısı | @sec:turm-busy-beaver |

---
title: Temsil edilebilir fonksiyonlar
source: content/F2-logic/11-incompleteness/03-inc-representable.md
source_hash: "1856fe99"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:inc-beta, özyinelemeyle tanımlanan fonksiyonların grafiklerinin $\mathfrak{N}$ içinde formüllerle tanımlandığını gösterdi. Eksiklik teoremleri için daha fazlasına ihtiyacımız var: yalnızca $\mathfrak{N}$ yapısı değil, bir teorinin aksiyomları da fonksiyonun değerlerini ispatlamalıdır. Sonuçlar $\mathsf{Q}$'yu içeren her teori için geçerli olsun diye zayıf $\mathsf{Q}$ teorisini kullanırız.

::: definition def:inc-representable (Temsil edilebilir fonksiyon ve küme)
1. Bütün $n_1, \dots, n_k \in \mathbb{N}$ için aşağıdaki koşul sağlandığında, bir $\varphi(x_1, \dots, x_k, y)$ formülü bir $f : \mathbb{N}^k \to \mathbb{N}$ fonksiyonunu $\mathsf{Q}$ içinde *temsil eder*:
$$ \mathsf{Q} \vdash \forall y \, \bigl( \varphi(\bar{n}_1, \dots, \bar{n}_k, y) \leftrightarrow y = \overline{f(n_1, \dots, n_k)} \bigr) . $$
Bir formülün $\mathsf{Q}$ içinde temsil ettiği fonksiyona **temsil edilebilir fonksiyon** (representable function) denir.
2. Bütün $n_1, \dots, n_k$ için şu koşul sağlandığında, bir $\varphi(x_1, \dots, x_k)$ formülü bir $R \subseteq \mathbb{N}^k$ kümesini $\mathsf{Q}$ içinde temsil eder: $(n_1, \dots, n_k) \in R$ ise $\mathsf{Q} \vdash \varphi(\bar{n}_1, \dots, \bar{n}_k)$, değilse $\mathsf{Q} \vdash \neg \varphi(\bar{n}_1, \dots, \bar{n}_k)$.
:::

$f$ fonksiyonunu temsil eden bir formül, $\mathfrak{N} \models \mathsf{Q}$ olduğu için $f$'nin grafiğini $\mathfrak{N}$ içinde de tanımlar. Karşıtı genel olarak doğru değildir: bir formül grafiği $\mathfrak{N}$ içinde tanımlayabilir, ama $\mathsf{Q}$ onun hakkında hiçbir şey ispatlamayabilir. Temsil etmek ispat ister, her girdi için bir ispat.

::: example ex:inc-representable (Temsil edilebilir fonksiyonlar ve kümeler)
1. $x_1 + x_2 = y$ formülü toplamayı temsil eder. @prop:pa-numerals içindeki madde 1 gereğince $\mathsf{Q} \vdash \bar{n} + \bar{m} = \overline{n + m}$ olur, sonra eşitlik kuralları $\mathsf{Q} \vdash \forall y \, (\bar{n} + \bar{m} = y \leftrightarrow y = \overline{n + m})$ sonucunu verir. Çarpma da aynı biçimde temsil edilir.
2. $\mathfrak{N}$ içinde sınırlı bir formülün tanımladığı her küme, @prop:pa-delta-zero-absolute gereğince o formül tarafından temsil edilir. Yani çift sayılar, asal sayılar ve $\beta$'nın grafiği temsil edilebilir kümelerdir.
3. $y = x_1$ formülü birim fonksiyonu, $y = \bar{7}$ formülü ise değeri $7$ olan sabit fonksiyonu temsil eder.
:::

İkinci örnekte formül sınırlıdır, bu yüzden sonlu bir arama her örneğe karar verir ve $\mathsf{Q}$ içindeki ispat bu aramayı izler. Bir fonksiyonu hesaplayan program da bir arama yapar, ama döngülerinin sınırları önceden bilinmek zorunda değildir. Yine de programın verilen bir girdi üzerindeki hesabı sonlu bir nesnedir, bir adımlar dizisidir. $\beta$ fonksiyonu bu diziyi kodlar ve onun var olması $\mathsf{Q}$'nun ispatladığı doğru bir $\Sigma_1$ cümlesidir. Sonraki teoremin fikri budur. İspatı bir programın kesin tanımını gerektirir ve ikisini de F5 Hesaplanabilirlik verir.

::: proposition prop:inc-representability (Temsil edilebilirlik teoremi, ispatsız)
1. Bir programın hesapladığı her $f : \mathbb{N}^k \to \mathbb{N}$ fonksiyonu $\mathsf{Q}$ içinde temsil edilebilir.
2. Üyeliğine bir programın karar verdiği her $R \subseteq \mathbb{N}^k$ kümesi $\mathsf{Q}$ içinde temsil edilebilir.
:::

Burada “bir program $f$'yi hesaplar”, programın her $(n_1, \dots, n_k)$ girdisinde $f(n_1, \dots, n_k)$ çıktısıyla durması demektir. Her büyüklükte sayıyı işleyen herhangi bir programlama dili işe yarar, örneğin Go. F5, olağan kesin tanımların aynı fonksiyon sınıfını verdiğini gösterir: *hesaplanabilir fonksiyonlar*. Üyeliğine bir programın karar verdiği kümeye *karar verilebilir* küme, bir programın elemanlarını ve yalnızca onları yazdırdığı kümeye ise *listelenebilir* küme denir.

## Kodlama fonksiyonları hesaplanabilirdir

@sec:inc-numbering içindeki iki fonksiyona aşağıda ihtiyacımız var. Bunlar hesaplanabilirdir, bu yüzden @prop:inc-representability onlara uygulanır.

1. *Sayı terimi fonksiyonu* $\mathrm{num}(n) = \ulcorner \bar{n} \urcorner$. $\bar{n}$ sayı terimi, $n$ tane $S$ içeren resmî $S S \cdots S \, 0$ dizgisidir, dolayısıyla $\mathrm{num}(n) = \langle 13, \dots, 13, 12 \rangle$ olur ve $13$ girdisi $n$ kez yer alır.
2. *Köşegen fonksiyonu* $\mathrm{diag}$. $x = v_0$ olmak üzere, $\chi(x)$ formülünün Gödel numarası $m$ ise $\mathrm{diag}(m) = \ulcorner \chi(\bar{m}) \urcorner$ olsun. Bu, $x$'in serbest bulunuşlarının yerine $m$'nin sayı terimi konunca ortaya çıkan formülün numarasıdır. Diğer $m$ değerleri için $\mathrm{diag}(m) = 0$ olsun.

Bir program $\mathrm{diag}$'ı hesaplar: $m$'yi @alg:inc-decode ile çözün, $v_0$'ın serbest bulunuşlarını $\bar{m}$ sayı terimiyle değiştirin ve sonucu @alg:inc-encode ile kodlayın. $\bar{m}$ kapalı olduğu için onun hiçbir değişkeni yakalanamaz. @prop:inc-representability içindeki madde 1 gereğince bir $\mathrm{Diag}(x, y)$ formülü $\mathrm{diag}$'ı $\mathsf{Q}$ içinde temsil eder.

@prop:inc-derivation-check içindeki bağıntı da, aksiyom kümesi karar verilebilir olan her $T$ teorisi için karar verilebilirdir. @prop:inc-representability içindeki madde 2 gereğince bir formül onu temsil eder. @sec:inc-statements bu formülü kullanır.

::: check chk:inc-representable
1. $x_1 \cdot x_1 = y$ formülünün $n \mapsto n^2$ fonksiyonunu $\mathsf{Q}$ içinde temsil ettiğini gösterin.
2. $\mathrm{num}(2)$ değerini ve $\neg (x = 0)$ formülünün Gödel numarasını hesaplayın. $\mathrm{diag}(\ulcorner \neg (x = 0) \urcorner)$ numarası hangi formüle aittir?
3. Bir $\varphi(x)$ formülü $\mathfrak{N}$ içinde bir $R$ kümesini tanımlıyor ve her $n \in R$ için $\mathsf{Q} \vdash \varphi(\bar{n})$ oluyor. $\varphi$ formülü $R$'yi $\mathsf{Q}$ içinde temsil eder mi?
:::

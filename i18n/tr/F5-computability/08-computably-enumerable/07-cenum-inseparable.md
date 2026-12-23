---
title: Ayrılamaz kümeler
source: content/F5-computability/08-computably-enumerable/07-cenum-inseparable.md
source_hash: "6702bb33"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ayrık iki h.s. küme $A$ ve $B$, iki program verir: biri $A$'ya üyeliği, diğeri $B$'ye üyeliği doğrular. $A \cup B = \mathbb{N}$ ise @thm:cenum-complement gereğince $A$ karar verilebilir olur. Değilse, karar verilebilir bir küme yine de bu kümeleri ayırabilir: $A$'nın tamamını bir tarafa, $B$'nin tamamını öbür tarafa koyabilir. Bu kısım, bunun her zaman mümkün olmadığını gösterir.

::: definition def:cenum-inseparable (Özyinelemeli ayrılamazlık)
Karar verilebilir bir $C$ kümesi, $A \subseteq C$ ve $B \cap C = \emptyset$ ise ayrık $A, B \subseteq \mathbb{N}$ kümelerini *ayırır*. Hiçbir karar verilebilir küme $A$ ve $B$'yi ayırmıyorsa bu kümelere **özyinelemeli ayrılamaz** (recursively inseparable) denir.
:::

::: lean def:cenum-inseparable
:::

$A$ karar verilebilir değilse $A$ ve $\overline{A}$ özyinelemeli ayrılamazdır, çünkü onları ayıran tek küme $A$'dır. İlginç durum, birleşimi sonsuz çoklukta sayıyı dışarıda bırakan iki h.s. kümedir.

::: theorem thm:cenum-inseparable (Özyinelemeli ayrılamaz h.s. kümeler)
Şu kümeleri ele alalım:
$$ A = \{ e : \varphi_e(e) = 0 \}, \qquad B = \{ e : \varphi_e(e) = 1 \} $$
Bu kümeler h.s., ayrık ve özyinelemeli ayrılamazdır.
:::

::: proof
$A$, $P_e$ programını $e$ üzerinde çalıştıran ve çıktı $0$ ise duran, değilse döngüye giren fonksiyonun tanım kümesidir. Yani $A$ h.s.'dir ve $B$ de aynı biçimde h.s.'dir. $\varphi_e(e)$ en çok bir değer aldığı için kümeler ayrıktır. Karar verilebilir bir $C$ kümesinin bunları ayırdığını varsayalım. $\chi_C$ fonksiyonu tam ve hesaplanabilirdir. $c$, onun bir indisi olsun. $c \in C$ ise $\varphi_c(c) = 1$ olur, yani $c \in B$ olur. Oysa $B$, $C$ ile ayrıktır. $c \notin C$ ise $\varphi_c(c) = 0$ olur, yani $c \in A \subseteq C$ olur. İki durum da imkânsızdır.
:::

::: lean thm:cenum-inseparable
:::

İspat, @thm:halt-halting içindeki köşegen yönteminin küçük bir değişikliğle uygulanmasıdır. $c$ programına kendisi sorulur ve ayıran küme, $c$'nin yaptığının tersini öngörür. @fig:cenum-inseparable bunu çizer. $A$ da $B$ de karar verilebilir değildir: karar verilebilir bir $A$ kümeleri ayırırdı, karar verilebilir bir $B$'nin tümleyeni de ayırırdı.

::: figure fig:cenum-inseparable {fig=f5-cenum-inseparable width=0.85}
$\mathbb{N}$ içinde $A = \{ e : \varphi_e(e) = 0 \}$ ve $B = \{ e : \varphi_e(e) = 1 \}$ kümeleri ve $A$'yı kapsayan, $B$'den kaçınan karar verilebilir bir $C$ kümesi. $\chi_C$'nin indisi $c$ yerleştirilemez: $C$'nin içinde kendi üzerinde $1$ verir ve $B$'ye ait olur, $C$'nin dışında $0$ verir ve $A$'ya ait olur.
:::

Bölüm 9 bu tür ikilileri teoriler için kullanır. Tutarlı bir teori, $e \in A$ olan her $e$ için “$e \in A$” diyen cümleleri ispatlıyor ve $e \in B$ için bu cümleleri çürütüyorsa, teoremleri karar verilebilir olsaydı $A$'yı $B$'den ayırırdı. Demek ki teori karar verilemezdir ve aksiyomları h.s. ise eksiktir. Bölüm 9 ayrıca böyle bir ikiliyi Tennenbaum teoremini ispatlamak için kullanır.

::: check chk:cenum-inseparable
1. $\{ e : \varphi_e(e) = 2 \}$ kümesi $A$ ve $B$ ile ayrık mıdır? H.s. midir?
2. Çift sayıları $\{ 1 \}$ kümesinden ayıran karar verilebilir bir küme verin.
3. $A \cup B$ neden karar verilebilir değildir?
:::

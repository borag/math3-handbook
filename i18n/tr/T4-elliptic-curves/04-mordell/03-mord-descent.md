---
title: İniş teoremi
source: content/T4-elliptic-curves/04-mordell/03-mord-descent.md
source_hash: "11956112"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Fermat'nın inişi, hiçbiri kalmayana kadar giderek daha küçük çözümler kurar (@prop:dio-descent). Mordell'in ispatı bunu ileri doğru işletir: bir noktadan yola çıkıp daha küçük yükseklikli noktalar kurar ve bunu, yükseklik bir sınırın altına düşene kadar sürdürür. Bu akıl yürütme yalnızca grubu ve yüksekliği kullanır, bu yüzden onu soyut bir değişmeli $\Gamma$ grubu için ifade ederiz.

::: theorem thm:mord-descent (İniş teoremi)
$\Gamma$ bir değişmeli grup olsun ve $h : \Gamma \to \mathbb{R}$, her $P \in \Gamma$ için $h(P) \geq 0$ olan bir fonksiyon olsun. Şunları varsayın.

(a) Her gerçek $B$ sayısı için $\{P \in \Gamma : h(P) \leq B\}$ kümesi sonludur.

(b) Her $Q \in \Gamma$ için, her $P \in \Gamma$ için $h(P + Q) \leq 2h(P) + \kappa_Q$ olacak biçimde gerçek bir $\kappa_Q$ sayısı vardır.

(c) Her $P \in \Gamma$ için $h(2P) \geq 4h(P) - \kappa$ olacak biçimde gerçek bir $\kappa$ sayısı vardır.

(d) $\Gamma/2\Gamma$ bölüm grubu sonludur.

O zaman $\Gamma$ sonlu üreteçlidir. $Q_1, \dots, Q_n$, $2\Gamma$'nın yan kümelerini temsil ediyorsa, $\Gamma$ grubu $Q_1, \dots, Q_n$ ile $S = \{R \in \Gamma : h(R) \leq \kappa + \kappa'\}$ sonlu kümesi tarafından üretilir. Burada $\kappa' = \max_i \kappa_{-Q_i}$'dir.
:::

Buna **iniş teoremi** (descent theorem) denir. Sabitler pozitif, negatif ya da sıfır olabilir. İspat $S$'nin boş olmadığını gösterir, bu yüzden aslında $\kappa + \kappa' \geq 0$'dır.

::: proof
$P \in \Gamma$ seçin ve $B = \kappa + \kappa'$ alın. İspat, $P$'yi $Q_i$'ler ve $S$ cinsinden yazan bir algoritmadır.

1. $P_0 = P$ ve $j = 0$ alın.
2. $h(P_j) \leq B$ ise durun.
3. $P_j$'yi içeren $2\Gamma$ yan kümesini bulun, örneğin $P_j \in Q_{i_j} + 2\Gamma$ olsun. $P_j = Q_{i_j} + 2P_{j+1}$ olacak biçimde $P_{j+1}$ seçin.
4. $j$'yi 1 artırın ve adım 2'ye gidin.

Her adım yüksekliği küçültür. (c) ve ardından $Q = -Q_{i_j}$ için (b) gereğince şu bulunur:
$$ 4h(P_{j+1}) \leq h(2P_{j+1}) + \kappa = h(P_j - Q_{i_j}) + \kappa \leq 2h(P_j) + \kappa' + \kappa . $$
Yani $h(P_{j+1}) \leq \tfrac12 h(P_j) + \tfrac14 B$ olur. Adım 3'te $h(P_j) > B$ olduğundan $\tfrac14 B < \tfrac14 h(P_j)$ ve
$$ h(P_{j+1}) < \tfrac34 h(P_j) . $$
Demek ki algoritma çalıştığı sürece $h(P_j)$ yükseklikleri kesin olarak azalır. O zaman $P_j$ noktaları birbirinden farklıdır ve (a) gereğince sonlu olan $\{R : h(R) \leq h(P)\}$ kümesinde yer alırlar. Böylece algoritma bir $m$ adımında, $h(P_m) \leq B$ ile, yani $P_m \in S$ ile durur.

Şimdi zincir boyunca geri dönün. Her $P_j = Q_{i_j} + 2P_{j+1}$ eşitliğini bir öncekinde yerine koymak şunu verir:
$$ P = Q_{i_0} + 2Q_{i_1} + 4Q_{i_2} + \dots + 2^{m-1}Q_{i_{m-1}} + 2^mP_m . $$
Yani $P$, $Q_i$'ler ve $S$ tarafından üretilen alt grupta yer alır. $P$ keyfî olduğundan bunlar $\Gamma$'yı üretir. (a) gereğince $S$ sonludur, dolayısıyla $\Gamma$ sonlu üreteçlidir.
:::

$2\Gamma$'nın yan kümeleri bilindiğinde ispat yapıcıdır. $2P_{j+1} = P_j - Q_{i_j}$ olacak biçimde $P_{j+1}$'yi bulmak bir noktayı yarıya bölmek demektir. Bir eğri üzerinde bu, $x(P_{j+1})$ için dördüncü dereceden bir denklem çözmektir.

## Kondüktörü 37 olan eğride bir iniş

$y^2 + y = x^3 - x$ eğrisinde $\Gamma = \mathbb{Z}P$, naif yükseklikle birlikte $P = (0, 0)$ tarafından üretilen alt grup olsun. Bu grup, @sec:mord-statement kısmında gösterildiği gibi sonsuz devirlidir ve @sec:mord-height-lemmas kısmındaki yükseklik lemmaları bu grup için (b) ve (c) özelliklerini sağlar. $2\Gamma$'nın yan kümeleri $2\Gamma$ ve $P + 2\Gamma$'dır; temsilcileri $O$ ve $P$'dir. İnişe yüksekliği $20.34$ olan $20P$'den başlayın (@fig:mord-descent).

- $20P = O + 2 \cdot 10P$, yani $P_1 = 10P$, yüksekliği $5.08$.
- $10P = O + 2 \cdot 5P$, yani $P_2 = 5P$, yüksekliği $1.39$.
- $5P = P + 2 \cdot 2P$, yani $P_3 = 2P$, yüksekliği 0.

Yükseklikler, (c)'nin öngördüğü gibi her adımda yaklaşık dörtte birine iner. İspat, yükseklik $\kappa + \kappa'$'yi aşmadığı anda durur. Bu eğri için bu sabitleri hesaplamadık, bu yüzden resim, yarıya bölmeyi 0 yüksekliğine kadar sürdürür.

::: figure fig:mord-descent {fig=t4-mord-descent width=0.9}
$y^2 + y = x^3 - x$ üzerinde, $P = (0, 0)$ ile $20P$'den iniş. Her adım bir yan küme temsilcisini, $O$ ya da $P$'yi, çıkarır ve yarıya böler. Yükseklikler $20.34$'ten $5.08$'e, $1.39$'a ve 0'a düşer.
:::

## Her varsayım neden gereklidir

(a), (c) ya da (d) varsayımından birini kaldırmak teoremi bozar. Aşağıdaki her örnekte grup sonlu üreteçli değildir ve varsayımlardan yalnızca biri sağlanmaz.

- $h = 0$ ile $(\mathbb{Q}, +)$ grubunda (b) ve (c) sağlanır ve $\mathbb{Q}/2\mathbb{Q} = 0$'dır. (a) sağlanmaz.
- @def:mord-height tanımındaki $h$ yüksekliğiyle $(\mathbb{Q}, +)$ grubunda (a) ve (d) sağlanır ve $H(x + y) \leq 2H(x)H(y)$ olduğundan (b) sağlanır. $h(2x) \leq h(x) + \log 2$ olduğundan (c) sağlanmaz.
- Tam sayıların $v = (v_1, v_2, \dots)$ sonlu dizilerinden oluşan $\mathbb{Z}^{\infty}$ grubunda, $h(v) = \sum_{i \geq 1} i v_i^2$ ile (a), (b) ve (c) sağlanır. Burada $h(2v) = 4h(v)$'dir ama $\Gamma/2\Gamma$ sonsuzdur.

$E(\mathbb{Q})$ için (a)'dan (c)'ye kadarki özellikler naif yükseklikten gelir. (a) özelliği @prop:mord-finite-height önermesidir, (b) ve (c) ise sonraki kısmın yükseklik lemmalarıdır. (d) özelliği @sec:mord-weak ve @sec:mord-general kısımlarındaki aritmetiği gerektirir.

::: check chk:mord-descent
1. $\Gamma = \mathbb{Z}$ grubunda $h(n) = n^2$ ve 0 ile 1 temsilcileriyle, 13'ten başlayarak inişi çalıştırın.
2. Aynı durumda (b)'nin $\kappa_Q = 2Q^2$ ile, (c)'nin $\kappa = 0$ ile sağlandığını gösterin.
3. İspatta $h(P_{j+1}) < \tfrac34 h(P_j)$ sınırı için neden $h(P_j) > B$ gerekir?
:::

---
title: Köşegen kesişimler ve durağan kümeler
source: content/F3-set-theory/09-filters-clubs/05-club-stationary.md
source_hash: "0ff9493b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:club-club-filter gereğince, $\kappa$'dan az sayıda club bir club içinde kesişir. $\kappa$ tane club için bu doğru değildir: $\alpha < \kappa$ için $\{\xi : \xi > \alpha\}$ kuyrukları club'dır ve kesişimleri boştur. Kesişimin köşegen biçimi bunu düzeltir. Bu kısım boyunca $\kappa$, sayılamaz bir düzenli kardinaldir.

::: definition def:club-diagonal-intersection (Köşegen kesişim)
Her $\alpha < \kappa$ için $X_\alpha \subseteq \kappa$ olsun. Dizinin **köşegen kesişim** (diagonal intersection) kümesi şudur:
$$
\mathop{\Delta}_{\alpha < \kappa} X_\alpha = \{\xi < \kappa : \xi \in X_\alpha \text{, şu değerlerin her biri için: } \alpha < \xi\}.
$$ {#eq:club-diagonal}
:::

::: lean def:club-diagonal-intersection
:::

Bir $\xi$ noktası, dizinin, indisi $\xi$'den küçük olan her kümesinde bulunuyorsa köşegen kesişimdedir. $\alpha \ge \xi$ için $X_\alpha$ içinde olması gerekmez. Kuyruklar için, her $\alpha < \xi$ için $\xi > \alpha$ olur, bu yüzden kuyrukların köşegen kesişimi $\kappa$'nın tamamıdır. @fig:club-diagonal tanımı bir tablo olarak gösteriyor.

::: figure fig:club-diagonal {fig=f3-club-diagonal width=0.75}
Her $X_\alpha$ kümesi için bir satırı ve her $\xi$ için bir sütunu olan bir tablo. Bir nokta, $\xi \in X_\alpha$ olduğunu gösterir. Yalnızca $\alpha < \xi$ köşegeninin üstündeki hücreler sayılır, bunlar gölgeli üçgendedir. Üçgendeki hücrelerinin her biri nokta taşıyan bir $\xi$ sütunu, renkli gösterilen köşegen kesişimdedir.
:::

::: proposition prop:club-diagonal (Club'ların köşegen kesişimleri)
Her $\alpha < \kappa$ için $C_\alpha$, $\kappa$ içinde bir club ise $\Delta_{\alpha < \kappa} C_\alpha$ da $\kappa$ içinde bir club'dır.
:::

::: proof
$D_\alpha = \bigcap_{\beta \le \alpha} C_\beta$ olsun. Bu, $\kappa$'dan az sayıda club'ın kesişimidir, dolayısıyla @thm:club-club-filter gereğince bir club'dır. $(D_\alpha)$ dizisi azalandır ve ancak ve ancak her $\beta < \xi$ için $\xi \in C_\beta$ ise her $\alpha < \xi$ için $\xi \in D_\alpha$ olur. Yani iki dizinin köşegen kesişimi aynı $C$ kümesidir ve $(C_\alpha)$ dizisinin azalan olduğunu varsayabiliriz.

*Kapalı.* $\sup (C \cap \xi) = \xi$ olan bir limit $\xi < \kappa$ alın ve $\alpha < \xi$ olsun. $\alpha < \nu < \xi$ olan her $\nu \in C$, $C$'nin tanımı gereğince $C_\alpha$ içindedir. Dolayısıyla $\sup (C_\alpha \cap \xi) = \xi$ olur ve $C_\alpha$ kapalı olduğu için $\xi \in C_\alpha$ olur. Bu her $\alpha < \xi$ için geçerlidir, yani $\xi \in C$.

*Sınırsız.* $\beta < \kappa$ olsun. $\beta_0 = \beta$ alın ve $\beta_{n+1}$, $C_{\beta_n}$ kümesinin $\beta_n$'den büyük en küçük elemanı olsun. $\xi = \sup_n \beta_n$ olsun. $\operatorname{cf} \kappa > \omega$ olduğu için $\xi < \kappa$ olur ve $\xi$ bir limittir. $\alpha < \xi$ olsun ve $\alpha < \beta_n$ olan bir $n$ alın. Dizi azalan olduğu için her $m \ge n$ için $\beta_{m+1} \in C_{\beta_m} \subseteq C_\alpha$ olur. Dolayısıyla $\sup (C_\alpha \cap \xi) = \xi$ ve $\xi \in C_\alpha$ olur. Böylece $\xi \in C$ ve $\xi > \beta$ olur.
:::

::: lean prop:club-diagonal
:::

Bir club, her başka club ile kesişir. Bu özelliğe sahip kümeler bölümün geri kalanının konusudur.

::: definition def:club-stationary (Durağan küme)
$\kappa$ içindeki her club $C$ için $S \cap C \ne \emptyset$ ise $S \subseteq \kappa$ kümesine $\kappa$ içinde **durağan** (stationary) küme denir.
:::

::: lean def:club-stationary
:::

İki club bir club içinde kesiştiği için her club durağandır. Daha genel olarak, club filtresindeki her küme durağandır. Bir küme ancak ve ancak tümleyeni bir club içeriyorsa durağan değildir. Bu yüzden durağan olmayan kümeler, club filtresinin duali olan ideali, yani *durağan olmayan ideali* oluşturur. $S$ durağan ve $C$ bir club ise $S \cap C$ durağandır: her $D$ club'ı için $S \cap C \cap D = S \cap (C \cap D) \ne \emptyset$ olur. Durağan bir küme, $\kappa$'dan az sayıda $S_i$ kümesinin birleşimi ise bir $S_i$ durağandır. Hiçbiri durağan değilse, her $i$ için $S_i$ ile ayrık bir $C_i$ club'ı alın. $\bigcap_i C_i$ club'ı $S$ ile ayrıktır, bu bir çelişkidir.

Durağan bir küme club olmak zorunda değildir ve bir club içermek zorunda da değildir. $\omega_2$ üzerinde, kofinalitesi $\omega$ olan ordinaller bir örnek verir.

::: proposition prop:club-cof-omega-stationary (Club olmayan bir durağan küme)
$S = \{\alpha < \omega_2 : \operatorname{cf} \alpha = \omega\}$ kümesi $\omega_2$ içinde durağandır ve club değildir.
:::

::: proof
*Durağan.* $C$, $\omega_2$ içinde bir club olsun. $C$ sınırsız olduğundan $C$ içinde $c_0 < c_1 < \dots$ seçebiliriz; her $c_{n+1}$, $C$'nin $c_n$'den büyük en küçük elemanıdır. $\alpha = \sup_n c_n$ olsun. $\omega_2$ düzenli olduğu için $\alpha < \omega_2$ olur ve $C$ kapalı olduğu için $\alpha \in C$ olur. $\{c_n : n \in \omega\}$ kümesi $\alpha$ içinde kofinaldir ve sıra tipi $\omega$'dır, dolayısıyla $\operatorname{cf} \alpha = \omega$ ve $\alpha \in S$ olur.

*Kapalı değil.* Her $\xi < \omega_1$ için $\omega \cdot (\xi + 1) = \omega \cdot \xi + \omega$ ordinalinin kofinalitesi $\omega$'dır, yani bu ordinal $S$ içindedir. Bu ordinaller $\omega_1$ içinde kofinaldir, dolayısıyla $\sup (S \cap \omega_1) = \omega_1$ olur. Ama $\operatorname{cf} \omega_1 = \omega_1$ olduğundan $\omega_1 \notin S$ olur ve $S$ kapalı değildir.
:::

$c_0 < c_1 < \dots$ dizisinin yerine uzunluğu $\omega_1$ olan artan bir dizi alan aynı ispat, kofinalitesi $\omega_1$ olan ordinallerin $\omega_2$ içinde durağan bir küme oluşturduğunu gösterir (@exr:club-stationary-unbounded). Bu küme $S$ ile ayrıktır. Yani ne $S$ ne de tümleyeni bir club içerir ve $\omega_2$ üzerindeki club filtresi bir ultrafiltre değildir.

::: check chk:club-stationary
1. $X_\alpha = \{\xi : \xi > \alpha + 1\}$ için $\Delta_{\alpha < \omega_1} X_\alpha$ kümesini bulun.
2. Ardıl ordinallerin kümesi $\omega_1$ içinde durağan mıdır?
3. $S \subseteq \omega_1$ durağan olsun. Her sayılabilir $A$ kümesi için $S \setminus A$ kümesinin durağan olduğunu gösterin.
:::

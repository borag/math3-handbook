---
title: Ulam teoremi
source: content/F3-set-theory/09-filters-clubs/07-club-ulam.md
source_hash: "eee5096d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lebesgue ölçüsü, $[0, 1]$ aralığının geniş bir ailedeki her alt kümesine $0$ ile $1$ arasında bir büyüklük verir ve bu büyüklük sayılabilir çoklukta ayrık kümeler üzerinden toplanır. Bir kümenin her alt kümesine bu özelliklerle bir büyüklük verilebilir mi? Soruyu yalnızca $0$ ve $1$ değerlerini alan ölçüler için soruyoruz. $\omega_1$ üzerinde cevap hayırdır.

::: theorem thm:club-ulam (Ulam teoremi)
Seçim aksiyomunu varsayın. Aşağıdaki üç özelliğe sahip bir $\mu : \mathcal{P}(\omega_1) \to \{0, 1\}$ fonksiyonu yoktur.

1. $\mu(\omega_1) = 1$.
2. Her $\alpha < \omega_1$ için $\mu(\{\alpha\}) = 0$.
3. $\omega_1$'in ikişer ikişer ayrık alt kümelerinden oluşan her $(A_n)_{n \in \omega}$ dizisi için $\mu(\bigcup_n A_n) = \sum_n \mu(A_n)$.
:::

Önce $\mu$'yü bir ultrafiltreye dönüştürürüz. $U = \{A : \mu(A) = 1\}$ olsun. Özellik 3 gereğince $\mu(A) + \mu(\omega_1 \setminus A) = 1$ olur, bu yüzden $U$, $A$'yı ya da tümleyenini içerir, ikisini birden içermez. $A \subseteq B$ ise $\mu(B) = \mu(A) + \mu(B \setminus A) \ge \mu(A)$ olur. Ölçüsü $0$ olan kümelerin sayılabilir bir birleşiminin ölçüsü $0$'dır: birleşimi, verilen kümelerin alt kümelerinin ayrık bir birleşimi olarak yazın. Böylece $U$, De Morgan kurallarıyla sayılabilir kesişimler altında kapalı olan ve hiçbir tek elemanlı küme içermeyen bir ultrafiltredir. Tersine, böyle bir ultrafiltre üç özelliği sağlayan bir $\mu$ verir. O hâlde @thm:club-ulam şunu söyler:

*$\omega_1$ üzerinde sayılabilir kesişimler altında kapalı, esas olmayan bir ultrafiltre yoktur.*

Böyle bir $U$ ultrafiltresi hiçbir sayılabilir $A$ kümesini içermez. $\omega_1 \setminus A$ kümesi, her biri $U$'da olan sayılabilir çoklukta $\omega_1 \setminus \{\alpha\}$ ($\alpha \in A$) kümesinin kesişimidir. Yani $\omega_1 \setminus A \in U$ olur. Aynı argüman, $\bigcup_n A_n$ sayılabilir birleşimi $U$'daysa bir $A_n$'nin $U$'da olduğunu gösterir.

::: proof
$U$'nun $\omega_1$ üzerinde sayılabilir kesişimler altında kapalı, esas olmayan bir ultrafiltre olduğunu varsayın. Her $\beta < \omega_1$ sayılabilirdir. Seçim aksiyomuyla her $\beta$ için bir $f_\beta : \beta \to \omega$ bire bir fonksiyonu seçeriz. $\alpha < \omega_1$ ve $n \in \omega$ için şunu tanımlayın:
$$
A_{\alpha, n} = \{\beta < \omega_1 : \alpha < \beta \text{ ve } f_\beta(\alpha) = n\}.
$$ {#eq:club-ulam-matrix}
Bu, *Ulam matrisi*dir ve @fig:club-ulam-matrix içindeki resimde gösterilmiştir. İki özelliği vardır.

1. *Bir satırdaki kümeler ayrıktır.* $\alpha \ne \alpha'$ olsun. $\beta \in A_{\alpha, n} \cap A_{\alpha', n}$ ise $f_\beta(\alpha) = f_\beta(\alpha') = n$ olur. $f_\beta$ bire bir olduğu için bu imkânsızdır.
2. *Bir sütun $\omega_1$'in hemen hemen tamamını örter.* Sabit bir $\alpha$ için $\bigcup_n A_{\alpha, n} = \{\beta : \beta > \alpha\}$ olur ve bunun tümleyeni $\alpha + 1$ sayılabilirdir.

Özellik 2 gereğince her $\alpha$ için $\bigcup_n A_{\alpha, n} \in U$ olur. Dolayısıyla bir $A_{\alpha, n}$ kümesi $U$'dadır. Böyle $n$'lerin en küçüğüne $n_\alpha$ deyin. $\alpha \mapsto n_\alpha$ dönüşümü $\omega_1$'den $\omega$'ya gider, bu yüzden bire bir değildir ve $n_\alpha = n_{\alpha'} = n$ olan $\alpha \ne \alpha'$ vardır. O zaman $A_{\alpha, n}$ ve $A_{\alpha', n}$ ikisi de $U$'dadır ve özellik 1 gereğince ayrıktır. Bu imkânsızdır.
:::

::: figure fig:club-ulam-matrix {fig=f3-club-ulam-matrix width=0.8}
Ulam matrisi: her $n \in \omega$ için bir satır ve her $\alpha < \omega_1$ için bir sütun. Bir satırdaki $A_{\alpha, n}$ kümeleri ikişer ikişer ayrıktır. Bir sütundaki kümeler $\beta > \alpha$ olan bütün $\beta$'ları örter. $U$ her sütundan bir küme seçerse, renkli gösterilen seçimlerden ikisi aynı satırdadır.
:::

Demek ki $\omega_1$ üzerindeki club filtresi bir ultrafiltre değildir: @thm:club-club-filter gereğince sayılabilir kesişimler altında kapalıdır ve hiçbir sayılabilir küme içermez. Ulam matrisi daha fazlasını ispatlar. Sabit bir $\alpha$ için $\bigcup_n A_{\alpha, n}$ birleşimi bir kuyruk içerir, bu yüzden durağandır ve Kısım 9.5 gereğince bir $A_{\alpha, n}$ durağandır. Bu $n$'lerin en küçüğünü $n_\alpha$ alın. @prop:cho-countable-union gereğince $\omega_1$ sayılabilir kümelerin sayılabilir bir birleşimi değildir, bu yüzden sayılamaz çoklukta $\alpha$ aynı $n_\alpha$ değerine sahiptir. Bunların $A_{\alpha, n}$ kümeleri ikişer ikişer ayrık ve durağandır. Böylece $\omega_1$, $\aleph_1$ tane ikişer ikişer ayrık durağan kümenin ve arta kalan bir kümenin birleşimidir.

Aynı ispat, $\omega_1$ yerine her ardıl kardinal $\lambda^+$ için, $f_\beta : \beta \to \lambda$ bire bir fonksiyonlarıyla çalışır (@exr:club-ulam). $\kappa$ sayılamaz bir kardinal olsun ve $\kappa$'dan az sayıda kümenin kesişimi altında kapalı, esas olmayan bir ultrafiltre taşısın. Böyle bir $\kappa$ kardinaline *ölçülebilir* denir. Ulam teoremi $\omega_1$'in ölçülebilir olmadığını söyler. @exr:club-ulam ise aynısını her ardıl kardinal için söyler.

::: check chk:club-ulam
1. $\omega_1 \setminus A$ sayılabilirse $\mu(A) = 1$, değilse $\mu(A) = 0$ olsun. @thm:club-ulam içindeki özelliklerden hangisi sağlanmaz?
2. Hangi $\beta$'lar $\bigcup_n A_{5, n}$ içindedir? Bazı $n$ için $A_{5, n}$ boş olabilir mi?
3. İspat seçim aksiyomunu nerede kullanıyor?
:::

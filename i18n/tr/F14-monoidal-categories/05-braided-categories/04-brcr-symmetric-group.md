---
title: Komşularla simetrik grup
source: content/F14-monoidal-categories/05-braided-categories/04-brcr-symmetric-group.md
source_hash: "479676b0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi hangi ipin önde olduğunu unutun. O zaman iki kez yapılan bir çaprazlama birimdir, yani $s_i^2 = 1$ olur. Bu yeni bağıntılar, örgü bağıntılarıyla birlikte, simetrik grubu verir mi, yoksa daha fazla bağıntı mı gerekir?

::: theorem thm:brcr-symmetric-presentation (Simetrik grubun sunumu)
$n \ge 1$ olsun. $S_n$ simetrik grubunun üreteçleri $1 \le i \le n - 1$ için $s_i = (i \ \ i + 1)$, bağıntıları @eq:brcr-braid-relations ve $s_i^2 = 1$'dir.
:::

$(i \ \ i + 1)$ transpozisyonları bu bağıntıları sağlar ve $S_n$'yi üretir. Demek ki bu sunumla verilen grup en az $S_n$ kadar büyüktür. Daha büyük olmadığını görmek için yan kümeleri sayarız; önce $n = 4$ için.

::: example ex:brcr-cosets (Dört eleman)
$\Gamma$, üreteçleri $s_1, s_2, s_3$, bağıntıları ise teoremin $n = 4$ için verdiği bağıntılar olan grup, $H$ de $s_1$ ve $s_2$'nin ürettiği alt grup olsun. $p_1 = s_1 s_2 s_3$, $p_2 = s_2 s_3$, $p_3 = s_3$ ve $p_4 = 1$ olan dört elemana bakarız. Bir permütasyon olarak $p_k$, 4'ü $k$'ye gönderir. Bir $p_k H$ yan kümesini soldan bir üreteçle çarparsak yine dört yan kümeden birini elde ederiz. Örneğin $s_1 p_2 H = p_1 H$ ve $s_1 p_3 H = s_3 s_1 H = p_3 H$ olur. Ayrıca $s_2 p_1 H = s_2 s_1 s_2 s_3 H = s_1 s_2 s_1 s_3 H = s_1 s_2 s_3 s_1 H = p_1 H$ olur. @fig:brcr-cosets on iki çarpımın hepsini gösterir. Demek ki dört yan küme yeterlidir ve $\lvert \Gamma \rvert \le 4 \, \lvert H \rvert$ olur.
:::

::: figure fig:brcr-cosets {fig=f14-brcr-cosets width=0.85}
$n = 4$ için dört $p_k H$ yan kümesi bir sırada. Etiketi $s_i$ olan bir ayrıt, $s_i$ üretecinin yerlerini değiştirdiği iki yan kümeyi birleştirir; bir ilmek ise $s_i$'nin yan kümeyi koruduğu anlamına gelir. $p_k H$ yan kümesindeki bir permütasyon 4'ü $k$'ye gönderir, dolayısıyla resim aynı zamanda $s_1, s_2, s_3$'ün $1, 2, 3, 4$ sayıları üzerindeki etkisidir.
:::

::: proof
*@thm:brcr-symmetric-presentation için ispat.* $\Gamma_n$ bu sunumla verilen grup olsun. $s_i \mapsto (i \ \ i + 1)$ ile verilen $\Gamma_n \to S_n$ dönüşümü, @thm:pres-dyck ve @prop:brcr-first-maps için yapılan hesap gereğince vardır ve @prop:alt-transpositions-generate gereğince örtendir. Demek ki $\lvert \Gamma_n \rvert \le n!$ olduğunu göstermek yeterlidir. $n$ üzerinde tümevarım kullanırız. $n = 1$ için grup aşikârdır.

$n \ge 2$ olsun ve $H$, $\Gamma_n$'nin $s_1, \dots, s_{n - 2}$ ile üretilen alt grubu olsun. Bu elemanlar $\Gamma_{n - 1}$'in bağıntılarını sağlar. Demek ki $H$, $\Gamma_{n - 1}$'in bir görüntüsüdür ve $\lvert H \rvert \le (n - 1)!$ olur. $1 \le k \le n$ için, $p_n = 1$ olmak üzere, $p_k = s_k s_{k + 1} \cdots s_{n - 1}$ olsun.

*İddia.* Bütün $j$ ve $k$ için $s_j p_k$ elemanı $p_1 H, \dots, p_n H$ yan kümelerinden birindedir. Dört durum vardır.

- $j = k - 1$ ise $s_{k - 1} p_k = p_{k - 1}$ olur.
- $j = k$ ise $s_k p_k = s_k^2 \, p_{k + 1} = p_{k + 1}$ olur.
- $j < k - 1$ ise $s_j$, $p_k$'nin her harfiyle değişmelidir. Demek ki $s_j p_k = p_k s_j$ olur ve $j \le n - 2$ olduğundan $s_j \in H$'dir.
- $j > k$ ise $s_j$, $s_k, \dots, s_{j - 2}$ ile değişmelidir. Onu $s_{j - 1} s_j$'ye rastlayana kadar sağa taşırız ve $s_j s_{j - 1} s_j = s_{j - 1} s_j s_{j - 1}$ olur. Son harf $s_{j - 1}$, $s_{j + 1}, \dots, s_{n - 1}$ ile değişmelidir ve en sona gider. Demek ki $s_j p_k = p_k s_{j - 1}$ ve $s_{j - 1} \in H$ olur.

İddia gereğince $U = p_1 H \cup \dots \cup p_n H$ birleşimi her $j$ için $s_j U \subseteq U$ sağlar. $s_j^{-1} = s_j$ olduğundan $\Gamma_n$'nin her elemanı üreteçlerin bir çarpımıdır. $U$ kümesi $1 = p_n$'yi içerir, dolayısıyla $U = \Gamma_n$ olur. Buradan $\lvert \Gamma_n \rvert \le n \, \lvert H \rvert \le n \cdot (n - 1)! = n!$ elde edilir.
:::

İddiada $s_i^2 = 1$ bağıntısı yalnızca bir durumda, $j = k$ durumunda kullanılır. $\pi \colon B_n \to S_n$'nin çekirdeği, her ipin yerine geri döndüğü *saf ip örgüleri*nin grubudur.

::: corollary cor:brcr-pure (Permütasyonun çekirdeği)
$\pi \colon B_n \to S_n$'nin çekirdeği, $B_n$'nin $s_1^2, \dots, s_{n - 1}^2$'yi içeren en küçük normal alt grubudur. Elemanları, $g \in B_n$ olmak üzere $g s_i^{2} g^{-1}$ ve $g s_i^{-2} g^{-1}$ elemanlarının çarpımlarıdır.
:::

::: proof
$N$ bu en küçük normal alt grup olsun. O zaman $B_n / N$, $s_i$ üreteçleri ile örgü bağıntıları ve $s_i^2 = 1$ tarafından verilir. @thm:brcr-symmetric-presentation gereğince $B_n / N \to S_n$ dönüşümü bir izomorfizmadır, dolayısıyla $N = \ker \pi$ olur. Önermedeki çarpımlar bir alt grup oluşturur, eşlenik alma bu alt grubu korur ve bütün $s_i^2$'leri içeren her normal alt grup onu içerir. Demek ki bu alt grup $N$'dir.
:::

Sözle: iki ip örgüsünün permütasyonu ancak ve ancak, bazı çaprazlamalarda hangi ipin önde olduğu değiştirilerek biri öbürüne dönüştürülebiliyorsa aynıdır.

::: check chk:brcr-symmetric-group
1. @ex:brcr-cosets içindeki $\Gamma$'da $s_3 p_1 = p_1 h$ olan $h \in H$'yi bulun.
2. $S_3$'ün elemanlarını, $k \in \{1, 2, 3\}$ ve $h \in \{1, s_1\}$ olmak üzere, $p_k h$ olarak yazın.
:::

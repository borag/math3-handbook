---
title: "İndüklenmiş temsiller"
source: content/A8-representations-of-finite-groups/05-induction-reciprocity/02-indr-induced.md
source_hash: "772762ed"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\sigma: H \to \mathrm{GL}(W)$, $H$'nin bir temsili olsun. A6, @def:hadj-induced-module, $\operatorname{Ind}_H^G W = \mathbb{C}[G] \otimes_{\mathbb{C}[H]} W$ indüklenmiş modülünü kurdu. Bu kısım onun matrislerini yazar, sonra da karakterini hiç matris kullanmadan bulur.

## Blok matrisler

$H$'nin sol yan kümelerinin $g_1, \dots, g_t$ temsilcilerini seçin; böylece $G = g_1H \cup \dots \cup g_tH$ ve $t = [G : H]$ olur. A6 şunu gösterdi:
$$ \operatorname{Ind}_H^G W = \bigoplus_{i=1}^t g_i \otimes W, \qquad \dim \operatorname{Ind}_H^G W = [G : H]\dim W. $$
$g \in G$ ve her $i$ için, $h \in H$ olmak üzere $gg_i = g_jh$ yazın. O zaman $g(g_i \otimes w) = g_j \otimes \sigma(h)w$ olur. Demek ki $g$, $g_i \otimes W$ kopyasını $g_j \otimes W$ kopyasına gönderir ve orada $\sigma(h)$ ile etki eder.

$W$'nin bir tabanını seçin ve $t$ toplam teriminde onun kopyalarını kullanın. O zaman $g$'nin $\operatorname{Ind}W$ üzerindeki $\rho(g)$ matrisi, her biri $\dim W$ boyutunda olan blokların $t \times t$'lik bir dizisidir. $\sigma^{\circ}$, $G$ üzerinde, $H$'de $\sigma$'ya, $H$'nin dışında sıfır matrisine eşit olan fonksiyon olsun. $g_j^{-1}gg_i$ elemanı ancak ve ancak $gg_iH = g_jH$ ise $H$'dedir. Demek ki $j$ satırı ile $i$ sütunundaki blok şudur:
$$ \rho(g)_{ji} = \sigma^{\circ}(g_j^{-1}gg_i). $$
Blokların her sütununda sıfırdan farklı tam olarak bir blok vardır; her satırında da öyledir. $\dim W = 1$ ise $\rho(g)$, $1$ olan elemanlarının yerine $\sigma$'nın değerleri konmuş bir permütasyon matrisidir.

## $C_3$'ten $S_3$'e

$S_3$'te $r = (1\ 2\ 3)$ olmak üzere $H = C_3 = \langle r \rangle$ olsun; $W$ de $\sigma(r) = \omega$ olan doğru, yani Kısım 5.1'in $\lambda$ karakteri olsun. $g_1 = 1$ ve $g_2 = s = (1\ 2)$ alın. $s^{-1}rs = r^2$ olduğundan $r$ elemanı $g_1$'i $g_1 \cdot r$'ye, $s$'yi $s \cdot r^2$'ye gönderir. $s$ elemanı iki yan kümenin yerlerini değiştirir. Demek ki
$$ \rho(r) = \begin{pmatrix} \omega & 0 \\ 0 & \omega^2 \end{pmatrix}, \qquad \rho(s) = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}. $$
@fig:indr-blocks altı matrisi gösterir. İzleri $1$'de $2$, $r$ ve $r^2$'de $-1$, üç yansımada $0$'dır. Bu, düzlemin $\chi = 2, 0, -1$ karakteridir. Demek ki $\operatorname{Ind}_{C_3}^{S_3}\lambda$ indüklenmiş temsili üçgenin düzlemidir ve indirgenemezdir.

::: figure fig:indr-blocks {fig=a8-indr-blocks width=0.95}
$\lambda(r) = \omega$ olmak üzere $\operatorname{Ind}_{C_3}^{S_3}\lambda$'nın, $1 \otimes 1$, $s \otimes 1$ tabanındaki altı matrisi. Dönmeler köşegen matrisler, yansımalar köşegeni sıfır olan matrisler verir. Renklendirilmiş elemanlar sıfırdan farklı köşegen bloklarıdır; her matrisin altındaki sayı onun izidir.
:::

## İndüklenmiş bir temsilin karakteri

$\rho(g)$'nin izinde yalnızca köşegen bloklar hesaba katılır. $i$ satırı ile $i$ sütunundaki blok $\sigma^{\circ}(g_i^{-1}gg_i)$'dir. $\psi$, $W$'nin karakteri olsun; $\psi^{\circ}$ de $H$'de $\psi$'ye, $H$'nin dışında $0$'a eşit olsun. O zaman
$$ \chi_{\operatorname{Ind}W}(g) = \sum_{i=1}^t \psi^{\circ}(g_i^{-1}gg_i). $$
$h \in H$ olmak üzere $g_i$'nin yerine $g_ih$ koyarsak terim değişmez, çünkü bütün $y \in G$ için $\psi^{\circ}(h^{-1}yh) = \psi^{\circ}(y)$ olur. Demek ki $G$'nin tamamı üzerinden toplayıp $|H|$'ye bölebiliriz. Sonuç, $H$ üzerindeki her sınıf fonksiyonu için anlamlıdır.

::: definition def:indr-induced-character (İndüklenmiş sınıf fonksiyonu)
$\psi$, $H$ üzerinde bir sınıf fonksiyonu olsun; $\psi^{\circ}$ de $G$ üzerinde, $H$'de $\psi$'ye, $H$'nin dışında $0$'a eşit olan fonksiyon olsun. İndüklenmiş sınıf fonksiyonu şudur:
$$ \operatorname{Ind}_H^G \psi(g) = \frac{1}{|H|}\sum_{x \in G}\psi^{\circ}(x^{-1}gx). $$
$\psi$, $H$'nin bir karakteri ise $\operatorname{Ind}_H^G\psi$'ye **indüklenmiş karakter** (induced character) denir.
:::

::: lean def:indr-induced-character
:::

::: theorem thm:indr-induced-character (İndüklenmiş bir temsilin karakteri) {lean="none: Mathlib has induced representations but not the formula for their characters, and the proof is left to a later pass"}
$W$, $H$'nin karakteri $\psi$ olan bir temsili olsun.

1. $\operatorname{Ind}_H^G W$ temsilinin karakteri $\operatorname{Ind}_H^G \psi$'dir.
2. $H$ üzerindeki her $\psi$ sınıf fonksiyonu için $\operatorname{Ind}_H^G \psi$, $G$ üzerinde bir sınıf fonksiyonudur ve $\operatorname{Ind}_H^G$ doğrusaldır.
3. $C$, $g$'nin $G$'deki sınıfı olsun. O zaman
$$ \operatorname{Ind}_H^G \psi(g) = \frac{|G|}{|H|\,|C|}\sum_{h \in C \cap H}\psi(h). $$
Özel olarak $\operatorname{Ind}\psi(1) = [G : H]\psi(1)$ olur; $g$'nin hiçbir eşleniği $H$'de değilse $\operatorname{Ind}\psi(g) = 0$'dır.
:::

::: proof
Madde 1 yukarıdaki hesaptır. Madde 2 için $y \in G$ olsun. $x \mapsto yx$ değişken değiştirmesi $G$'den $G$'ye birebir örten bir dönüşümdür, dolayısıyla
$$ \operatorname{Ind}\psi(ygy^{-1}) = \frac{1}{|H|}\sum_{x \in G}\psi^{\circ}(x^{-1}ygy^{-1}x) = \frac{1}{|H|}\sum_{x \in G}\psi^{\circ}((y^{-1}x)^{-1}g(y^{-1}x)) = \operatorname{Ind}\psi(g). $$
Doğrusallık formülden çıkar, çünkü $\psi \mapsto \psi^{\circ}$ doğrusaldır.

Madde 3 için, $G$ grubu $C$ üzerinde eşleme ile etki eder ve $g$'nin sabitleyeni, onun $C_G(g)$ merkezleyenidir. Yörünge-sabitleyen teoremi (A3, @thm:act-orbit-stabilizer) gereğince $|C_G(g)| = |G|/|C|$ olur. $x \mapsto x^{-1}gx$ dönüşümü $G$'yi $C$ üzerine gönderir ve her değeri $|C_G(g)|$ kez alır. Demek ki
$$ \sum_{x \in G}\psi^{\circ}(x^{-1}gx) = \frac{|G|}{|C|}\sum_{c \in C}\psi^{\circ}(c) = \frac{|G|}{|C|}\sum_{h \in C \cap H}\psi(h). $$
$|H|$'ye bölün. $g = 1$'de $C = \{1\}$'dir ve formül $|G|\psi(1)/|H|$ verir.
:::

Sınıf formülü, örneği bir kez daha ve matrissiz verir. $r$'de sınıf $C = \{r, r^2\}$'dir ve $C \cap H = C$ olur. Demek ki $\operatorname{Ind}\lambda(r) = \frac{6}{3 \cdot 2}(\omega + \omega^2) = -1$ olur. Hiçbir yansıma $H$'de değildir, dolayısıyla $\operatorname{Ind}\lambda$ yansımalarda $0$'dır.

İkinci bir örnek için $H = C_2 = \{1, s\}$ olsun ve $\varepsilon$ onun aşikâr olmayan karakteri olsun. $s$'nin sınıfının üç elemanı vardır ve bunlardan yalnızca $s$, $H$'dedir. Demek ki
$$ \operatorname{Ind}_{C_2}^{S_3}\varepsilon = 3, \ \tfrac{6}{2 \cdot 3}(-1), \ 0 = 3, -1, 0 = \operatorname{sgn} + \chi. $$
Burada indüklenmiş karakter indirgenebilirdir. Kısım 5.3 bunun nasıl öngörüleceğini gösterir.

## Bir indüklenmiş karakteri hesaplama

Sınıf formülü, $H$'de olanları bulmak için $G$'nin elemanları üzerinden bir kez geçmeyi gerektirir. `examples/A8/induce` paketi bu formülü, Bölüm 3'ün `examples/A8/characters` paketinin sınıfları ve kesin değerleriyle kullanır.

::: algorithm alg:indr-induce (İndüklenmiş karakter)
Girdi: $G$'nin sınıfları ile büyüklükleri, sınıflarıyla birlikte bir $H$ alt grubu ve $H$ üzerinde bir $\psi$ sınıf fonksiyonu. Çıktı: $G$'nin sınıfları üzerinde $\operatorname{Ind}_H^G\psi$.

1. $G$'nin her sınıfında $0$ değeriyle başlayın.
2. $H$'de olan her $x \in G$ için, $x$'in $G$'deki sınıfının değerine $\psi(x)$ ekleyin.
3. Her $C$ sınıfının değerini $|G|/(|H|\,|C|)$ ile çarpın ve değerleri döndürün.
:::

```go file=examples/A8/induce/induce.go region=induce
ind := make([]characters.Cyc, len(cl.Rep))
for c := range ind {
    ind[c] = characters.Int(psi[0].M, 0)
}
for x, j := range in {
    if j >= 0 {
        ind[cl.Of[x]] = ind[cl.Of[x]].Add(psi[clH.Of[j]])
    }
}
g, h := len(cl.G.Elems), len(clH.G.Elems)
for c := range ind {
    ind[c] = ind[c].Scale(big.NewRat(int64(g), int64(h*cl.Size[c])))
}
return ind
```

Burada `in[x]`, $x \in G$'nin $H$ içindeki indisidir; $x \notin H$ ise $-1$'dir. Maliyet, $G$ üzerinden bir geçiştir. Testler $C_3$'ten $S_3$'e indüklenen karakterleri ve Kısım 5.5'inkileri hesaplar.

## Adım adım indüksiyon

::: proposition prop:indr-transitivity (Adım adım indüksiyon) {lean="none: Mathlib has induced representations but not the formula for their characters, and the proof is left to a later pass"}
$K \le H \le G$ olsun ve $\varphi$, $K$ üzerinde bir sınıf fonksiyonu olsun. O zaman $\operatorname{Ind}_H^G\operatorname{Ind}_K^H\varphi = \operatorname{Ind}_K^G\varphi$ olur.
:::

::: proof
$\varphi' = \operatorname{Ind}_K^H\varphi$ olsun. $y \in G$ için
$$ (\varphi')^{\circ}(y) = \frac{1}{|K|}\sum_{z \in H}\varphi^{\circ}(z^{-1}yz). $$
$y \in H$ için bu, tanımdır. $y \notin H$ için iki taraf da $0$'dır, çünkü o zaman $z^{-1}yz \notin H$, dolayısıyla $z^{-1}yz \notin K$ olur. Demek ki
$$ \operatorname{Ind}_H^G\varphi'(g) = \frac{1}{|H|\,|K|}\sum_{z \in H}\sum_{x \in G}\varphi^{\circ}((xz)^{-1}g(xz)). $$
Sabit her $z$ için $x \mapsto xz$, $G$'den $G$'ye birebir örtendir. Demek ki iç toplam, $z$'nin $|H|$ değerinin her biri için $\sum_{y \in G}\varphi^{\circ}(y^{-1}gy)$'dir ve sonuç $\frac{1}{|K|}\sum_y \varphi^{\circ}(y^{-1}gy) = \operatorname{Ind}_K^G\varphi(g)$ olur.
:::

Modüller de uyuşur: $\mathbb{C}[G] \otimes_{\mathbb{C}[H]}(\mathbb{C}[H] \otimes_{\mathbb{C}[K]} W) \cong \mathbb{C}[G] \otimes_{\mathbb{C}[K]} W$ (@exr:indr-transitivity-modules). Temsillerin karakterleri için bu, önermeden ve @cor:chor-determines sonucundan da çıkar.

## Aşikâr karakter

::: proposition prop:indr-induced-perm (Aşikâr karakteri indükleme) {lean="none: Mathlib has induced representations but not the formula for their characters, and the proof is left to a later pass"}
$\operatorname{Ind}_H^G 1$ temsili, $G$'nin, sol yan kümelerin $G/H$ kümesi üzerindeki permütasyon temsilidir. Karakterinin $g$'deki değeri $|\{xH : gxH = xH\}|$, yani $g$'nin sabit bıraktığı yan kümelerin sayısıdır.
:::

::: proof
Aşikâr etkiyle $W = \mathbb{C}$ için $\sigma^{\circ}(g_j^{-1}gg_i)$, $gg_iH = g_jH$ ise $1$, değilse $0$'dır. Demek ki $\rho(g)$, yan kümelerin $g_iH \mapsto gg_iH$ permütasyonunun matrisidir. İzi, sabit kalan yan kümelerin sayısıdır.
:::

Bu, bölümün açılışındaki örnektir. $\{1, (1\ 2)\}$'nin yan kümeleri üçgenin köşeleridir ve $\operatorname{Ind}_{C_2}^{S_3}1$, $S_3$'ün $\{1, 2, 3\}$ üzerindeki $3, 1, 0$ karakteridir. $H = \{1\}$ için yan kümeler $G$'nin elemanlarıdır ve $\operatorname{Ind}_1^G 1$ düzenli temsildir (@exr:indr-regular).

::: check chk:indr-induced
1. $S_4$'te $V_4 = \{1, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$ olsun. $\operatorname{Ind}_{V_4}^{S_4}1$'i $S_4$'ün beş sınıfı üzerinde sınıf formülüyle hesaplayın.
2. $H$, $G$'de normal olsun. $H$ üzerindeki her $\psi$ sınıf fonksiyonu için $\operatorname{Ind}_H^G\psi$'nin $H$'nin dışında $0$ olduğunu gösterin.
3. Derecesi $5$ olan indirgenemez bir karakter, indeksi $2$ olan bir alt gruptan indüklenmiş olabilir mi?
:::

---
title: "İlk sonuçlar"
source: content/N15-several-complex-variables/06-levi-problem/04-lvpb-consequences.md
source_hash: "4064917d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sözde dışbükeylikle çalışmak kolaydır: Kısım 4.5'te onu koruyan işlemlerin bir listesi vardır. @thm:lvpb-levi gereğince liste artık holomorfluk bölgeleri için de doğrudur. Bazı maddeleri Kısım 3.6'dan biliniyordu. Bu kısımdaki ikisi bilinmiyordu ve bunları yalnızca holomorf fonksiyonlarla ispatlamak zordur.

## Sınırın bir özelliği

::: corollary cor:lvpb-local (Holomorfluk bölgesi olmak yerel bir özelliktir) {lean="none: not in Mathlib"}
$\Omega \subsetneq \mathbb{C}^n$ açık olsun. Her $p \in \partial\Omega$'nın, $\Omega \cap U$ bir holomorfluk bölgesi olacak biçimde açık bir $U$ komşuluğu olduğunu varsayalım. O zaman $\Omega$ bir holomorfluk bölgesidir.
:::

::: proof
@thm:plsh-holomorphy gereğince her $\Omega \cap U$ kümesi sözde dışbükeydir. @cor:plsh-local sonucunun 2. maddesi gereğince $\Omega$ sözde dışbükeydir. @thm:lvpb-levi teoremini kullanın.
:::

Varsayım, her $p$ için, $\Omega \cap U$ üzerinde $p$'de duran bir fonksiyon verir. Sonuç, bütün $\Omega$ üzerindeki fonksiyonlar hakkındadır. Demek ki Kısım 6.1'de eksik olan, yerel fonksiyonlardan global fonksiyonlara geçiş adımı buradadır ve zayıf noktalarda da geçerlidir. Karşıtı da doğrudur: $\Omega$ bir holomorfluk bölgesiyse, @prop:dhol-operations önermesinin 2. maddesi gereğince, her $B$ yuvarı için $\Omega \cap B$ de öyledir.

## Artan birleşimler

::: corollary cor:lvpb-union (Behnke ve Stein) {lean="none: not in Mathlib"}
$\Omega_1 \subseteq \Omega_2 \subseteq \cdots$, $\mathbb{C}^n$'de holomorfluk bölgeleri olsun. O zaman $\bigcup_k \Omega_k$ bir holomorfluk bölgesidir.
:::

::: proof
$\Omega_k$ kümeleri @thm:plsh-holomorphy gereğince sözde dışbükeydir. @prop:plsh-operations önermesinin 3. maddesi gereğince birleşim sözde dışbükeydir. Şimdi @thm:lvpb-levi teoremini kullanın.
:::

Bu, **birleşimler üzerine Behnke-Stein teoremi**dir (Behnke-Stein theorem on unions). Limit adımı Kısım 4.5'te bir satırdır: $-\log d_{\Omega_k}$ fonksiyonları azalarak $-\log d_\Omega$'ya yakınsar ve çoklu alt harmonik fonksiyonların azalan bir limiti çoklu alt harmoniktir. Bölüm 3'ün tanımlarının neden böyle bir satır vermediğine bakalım.

$\Omega = \bigcup_k \Omega_k$ olsun. $\Omega_k$ üzerinde, $\Omega_k$'nin sınırında duran fonksiyonlar biliyoruz, ama bunlar genel olarak $\Omega_{k+1}$'e genişlemez. Demek ki $\Omega$ üzerinde fonksiyon değildirler. Örtüleri de deneyebiliriz. Kompakt bir $K \subset \Omega$, $k \ge k_0$ için $\Omega_k$'nin içindedir ve her $\hat K_{\Omega_k}$ örtüsü kompakttır. Kısıtlamadan sonra daha büyük bir bölgenin daha az holomorf fonksiyonu vardır, dolayısıyla şu geçerlidir:
$$ \hat K_{\Omega_k} \subseteq \hat K_{\Omega_{k+1}} \subseteq \cdots . $$ {#eq:lvpb-growing}
Örtüler $k$ ile birlikte büyür. Bölüm 3'te hiçbir şey, onların limitte $\Omega$'nın sınırına gitmesini engellemez. $-\log d_{\Omega_k}(z)$ sayıları ise iyi yönde hareket eder.

::: example ex:lvpb-union (Kapalı formülü olan bir birleşim)
$k \ge 1$ için şu tanımı yapalım:
$$ \Omega_k = \Bigl\{ (z, w) \in \mathbb{C}^2 : \lvert w \rvert^2 \bigl( \lvert z \rvert^2 + \tfrac1k \bigr) < 1 \Bigr\} , \qquad \Omega = \{ (z, w) \in \mathbb{C}^2 : \lvert zw \rvert < 1 \} . $$ {#eq:lvpb-union}
Kümeler artar ve birleşimleri $\Omega$'dır: $\lvert zw \rvert < 1$ ise $\Omega_k$ için olan eşitsizlik büyük $k$'ler için sağlanır. Her $\Omega_k$, $v_k = \frac12 \log(\lvert z \rvert^2 + \frac1k)$ ile $\lvert w \rvert < e^{-v_k(z)}$ bölgesidir. Bu, @thm:lvpb-levi ve @prop:plsh-hartogs-domain gereğince ya da $B_2$ yuvarının $(z, w) \mapsto (zw, w/\sqrt k)$ altındaki ters görüntüsü olarak, bir holomorfluk bölgesidir.

$(0, 0.8)$'in $\Omega_k$'nin tümleyenine uzaklığı $k = 1$ için $0.200$, $k = 4$ için yaklaşık $0.769$ ve $k = 16$ için $0.882$'dir. $\Omega$ için yaklaşık $0.917$'dir. @fig:lvpb-union bölgeleri $\lvert z \rvert$ ve $\lvert w \rvert$ düzleminde ve $-\log d_{\Omega_k}$ fonksiyonunu bu noktada başlayan bir doğru parçası üzerinde gösteriyor.
:::

::: figure fig:lvpb-union {fig=n15-lvpb-union width=0.95 panels=2}
Solda: @eq:lvpb-union içindeki bölgeler, $k = 1, 4, 16$ için, ve birleşimleri; $(0, 0.8)$'den $(1.1, 0.8)$'e giden doğru parçasıyla birlikte. Sağda: aynı $k$'ler için ve $\Omega$ için, doğru parçasının noktalarında $-\log d_{\Omega_k}$. Fonksiyonlar azalarak en alttaki eğriye yakınsar. $k = 1$ için olan eğri, doğru parçasının $\Omega_1$'den çıktığı $\lvert z \rvert = 0.75$'te $\infty$'a gider.
:::

*Artan* sözcüğü gereklidir. @eq:dhol-figure içindeki $H$ Hartogs şekli, şu iki kümenin birleşimidir:
$$ \{ \lvert z \rvert < a , \ \lvert w \rvert < 1 \} \qquad \text{ve} \qquad \{ \lvert z \rvert < 1 , \ b < \lvert w \rvert < 1 \} . $$
İkisi de düzlem bölgelerinin çarpımıdır, dolayısıyla holomorfluk bölgeleridir, ama $H$ değildir.

Ters yönün yararlı bir durumu: her $\Omega$ holomorfluk bölgesi, $p$ @thm:plsh-exhaustion teoreminden olmak üzere, $\{ p < m \}$, $m \in \mathbb{N}$, kümelerinin birleşimidir. @prop:plsh-operations önermesinin 5. maddesi ve @thm:lvpb-levi gereğince bunlar, $\Omega$'daki kapanışları kompakt olan sınırlı holomorfluk bölgeleridir.

## Tüpler ve başka testler

Tüpler için yeni bir şeye gerek yoktur. @thm:plsh-tube, $T_\omega$'nın ancak ve ancak bağlantılı açık $\omega$ kümesi dışbükeyse bir holomorfluk bölgesi olduğunu söyler. Dışbükey $\omega$ için bunda yalnızca doğrusal fonksiyonlar kullanılmıştı. Demek ki bu bölge sınıfında Levi problemi bu bölümden önce çözülmüştü. @thm:dhol-reinhardt gereğince aynısı tam Reinhardt bölgeleri için de doğrudur. Düzlemdeki açık bir $G$ kümesi üzerinde bir $\lvert w \rvert < e^{-v(z)}$ Hartogs bölgesi farklıdır: orada $v$ herhangi bir alt harmonik fonksiyondur ve teoreme ihtiyacımız vardı.

$\bar\partial u = f$'nin çözümünün kendisinden gelen bir test daha vardır. Bu denklemin $\Omega \subseteq \mathbb{C}^2$ üzerinde her pürüzsüz kapalı $f$ için pürüzsüz bir çözümü varsa $\Omega$ bir holomorfluk bölgesidir. Bu, @prop:lvpb-converse önermesidir. Onu Kısım 6.6'da ispatlıyoruz, çünkü ispat bir fonksiyonu karmaşık bir doğrudan genişletir.

::: check chk:lvpb-consequences
1. $\Omega_1 \supseteq \Omega_2 \supseteq \cdots$ holomorfluk bölgeleri olsun. $\bigcap_k \Omega_k$'nin iç noktaları kümesi bir holomorfluk bölgesi midir? Cevap için bu bölüme ihtiyacınız var mı?
2. @cor:lvpb-local içinde “$\Omega \cap U$ bir holomorfluk bölgesidir” yerine “$\mathcal{O}(\Omega \cap U)$'da $p$ yakınında sınırlı olmayan bir fonksiyon vardır” koyun. Yeni ifadeyi $\Omega = \Delta^2 \setminus \{ (0, 0) \}$ ile $p = (0, 0)$ noktasında test edin.
3. $K$, $\{ (e^{i\theta}, 0) \}$ çemberi olsun. Onun, @eq:lvpb-union içindeki her $\Omega_k$'deki örtüsünü bulun. Örtü $k$'ye bağlı mıdır?
:::

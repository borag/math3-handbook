---
title: Rice-Shapiro teoremi
source: content/F5-computability/08-computably-enumerable/04-cenum-rice-shapiro.md
source_hash: "4b81429a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Rice teoremi gereğince aşikâr olmayan hiçbir indis kümesi karar verilebilir değildir. Yine de bazı indis kümeleri h.s. kümelerdir. $\{ e : W_e \ne \emptyset \}$ kümesi bunlardan biridir: $(x, t)$ ikililerini tarayın ve $P_e$ programının $x$ girdisi üzerindeki bir çalışmasının $t$ adımda durup durmadığına bakın. $\{ e : \varphi_e(3) = 5 \}$ kümesi de böyledir. Her iki durumda da $\varphi_e$ fonksiyonunun sonlu bir parçası, $e$ indisinin kümeye ait olduğunu zaten gösterir. Bu kısımda her h.s. indis kümesinin bu biçimde çalıştığını ispatlayacağız.

::: definition def:cenum-index-ce (Sonlu fonksiyonlar, h.s. sınıflar)
Tanım kümesi sonlu olan bir $\theta \colon \mathbb{N} \rightharpoonup \mathbb{N}$ kısmi fonksiyonuna *sonlu fonksiyon* denir. $\theta$ ve $\psi$ kısmi fonksiyonları için $\theta \subseteq \psi$, $\theta$'nın tanım kümesindeki her $x$ için $\psi(x) = \theta(x)$ demektir. Tek argümanlı kısmi hesaplanabilir fonksiyonların bir $\mathcal{C}$ sınıfının indis kümesi $\{ e : \varphi_e \in \mathcal{C} \}$ h.s. ise $\mathcal{C}$ sınıfına *h.s.* denir.
:::

::: lean def:cenum-index-ce
:::

::: theorem thm:cenum-rice-shapiro (Rice-Shapiro teoremi) {lean="none: the proof is long and is left to a later pass"}
$\mathcal{C}$, kısmi hesaplanabilir fonksiyonların h.s. bir sınıfı olsun. O zaman her kısmi hesaplanabilir $\psi$ için şu geçerlidir:
$$ \psi \in \mathcal{C} \iff \theta \in \mathcal{C} \text{ şu koşulu sağlayan bir sonlu fonksiyon için: } \theta \subseteq \psi . $$
:::

**Rice-Shapiro teoremi** (Rice-Shapiro theorem) adını Rice [@rice1956] ve Shapiro'dan [@shapiro1956] alır. @fig:cenum-rice-shapiro soldan sağa yönü tek bir fonksiyon üzerinde gösteriyor.

::: figure fig:cenum-rice-shapiro {fig=f5-cenum-rice-shapiro width=0.9}
$x = 0, \dots, 9$ için $\psi(x) = (x^2 + 3) \bmod 7$ fonksiyonu ve $0$ değerini alan kısmi fonksiyonların $\mathcal{C}$ sınıfı. Bu sınıfın indis kümesi h.s. kümedir: çıktısı $0$ olan bir girdi ve bir çalışma arayın. $\psi$'nin ilk $0$ değeri $x = 2$ noktasındadır, bu yüzden tanım kümesi $\{ 0, 1, 2 \}$ olan ve dolu çizilen sonlu $\theta$ fonksiyonu zaten $\mathcal{C}$ içindedir.
:::

::: proof
$A = \{ e : \varphi_e \in \mathcal{C} \}$ olsun; $A$ h.s. kümedir. İspatın her yarısı, o yarının sağlanmadığını varsayar ve bir $\overline{K} \le_m A$ indirgemesi kurar. @prop:cenum-union gereğince bu, $\overline{K}$ kümesini h.s. yapar. Bu da @prop:cenum-k-ce ile çelişir.

($\Rightarrow$) $\psi \in \mathcal{C}$ olsun ve hiçbir sonlu $\theta \subseteq \psi$ fonksiyonunun $\mathcal{C}$ içinde olmadığını varsayalım. s-m-n teoremi gereğince, $P_{g(e)}$ programı $x$ girdisi üzerinde şunu yapan tam hesaplanabilir bir $g$ vardır. $P_e$ programını $e$ girdisi üzerinde $x$ adım çalıştırır. Bu çalışma durmuşsa sonsuz döngüye girer; durmamışsa $\psi(x)$ değerini hesaplar. $e \notin K$ ise $\varphi_{g(e)} = \psi \in \mathcal{C}$ olur. $P_e$, $e$ girdisi üzerinde $t$ adım sonra duruyorsa $\varphi_{g(e)}$, $x < t$ girdilerinde $\psi$'ye eşittir ve başka yerde tanımsızdır. Bu, $\psi$'nin altında bir sonlu fonksiyondur, dolayısıyla $\mathcal{C}$ içinde değildir. Böylece $e \in \overline{K} \iff g(e) \in A$ olur.

($\Leftarrow$) $\theta \subseteq \psi$ sonlu olsun ve $\theta \in \mathcal{C}$ olsun; $\psi \notin \mathcal{C}$ varsayalım. s-m-n teoremi gereğince, $P_{g(e)}$ programı $x$ girdisi üzerinde şunu yapan tam hesaplanabilir bir $g$ vardır: $x$, $\theta$'nın tanım kümesindeyse $\theta(x)$ değerini çıktı verir; değilse önce $P_e$ programını $e$ girdisi üzerinde çalıştırır, sonra $\psi(x)$ değerini hesaplar. $e \in K$ ise $\varphi_{g(e)} = \psi \notin \mathcal{C}$ olur, çünkü $\theta \subseteq \psi$. $e \notin K$ ise $\varphi_{g(e)} = \theta \in \mathcal{C}$ olur. Yine $e \in \overline{K} \iff g(e) \in A$ olur.
:::

Teorem, bütün fonksiyonlar hakkındaki soruları sonlu parçalar hakkındaki sorulara çevirir. Sonlu parçalar kendi başlarına h.s. bir küme oluşturur (@exr:cenum-finite-codes). İlk kullanımları olumsuzdur.

::: proposition prop:cenum-tot (Tamlık, boşluk ve sonluluk)
$\mathrm{Tot} = \{ e : \varphi_e \text{ tamdır} \}$, $\overline{\mathrm{Tot}}$, $E = \{ e : W_e = \emptyset \}$ ve $\mathrm{Fin} = \{ e : W_e \text{ sonludur} \}$ kümelerinin hiçbiri h.s. değildir.
:::

::: proof
Birim fonksiyon tamdır, oysa hiçbir sonlu fonksiyon tam değildir. Bu yüzden tam fonksiyonlar sınıfı soldan sağa yönü bozar ve $\mathrm{Tot}$ h.s. değildir. Diğer üç sınıf boş fonksiyonu içerir; boş fonksiyon her fonksiyonun sonlu bir parçasıdır. Sağdan sola yön gereğince, onu içeren h.s. bir sınıf her kısmi hesaplanabilir fonksiyonu içerir. Üçünden hiçbiri bunu yapmaz, çünkü birim fonksiyon tamdır ve tanım kümesi sonsuzdur.
:::

::: lean prop:cenum-tot
:::

Demek ki $\mathrm{Tot}$ ne h.s. ne de ko-h.s. kümedir. $\mathrm{Tot} \le_m K$ indirgemesi $\mathrm{Tot}$ kümesini h.s. yapardı (@prop:cenum-union), $\overline{K}$ kümesine bir indirgeme ise onu ko-h.s. yapardı. İkisi de yoktur ve $\mathrm{Tot}$, Bölüm 7'de vaat edilen anlamda $K$'dan daha zordur. @fig:cenum-landscape bölümdeki kümeleri yerleştiriyor.

::: figure fig:cenum-landscape {fig=f5-cenum-landscape width=0.9}
H.s. kümeler ve ko-h.s. kümeler. Karar verilebilir kümelerde, örneğin $\emptyset$ ve çift sayılar kümesinde kesişirler. $K$ ve $K_0$ h.s. kümelerdir ve karar verilebilir değildir; tümleyenleri ko-h.s. kümelerdir ve h.s. değildir. $E$ kümesi de böyledir; tümleyeni $\{ e : W_e \ne \emptyset \}$ h.s. kümedir. $\mathrm{Tot}$ ve $\mathrm{Fin}$ iki sınıfın hiçbirinde yer almaz.
:::

::: check chk:cenum-rice-shapiro
1. $\{ e : 5 \in W_e \}$ kümesi h.s. kümedir. Hangi sonlu fonksiyonlar bir fonksiyonu bu kümenin sınıfına sokar?
2. $\{ e : \varphi_e \text{ sabit } 0 \text{ fonksiyonudur} \}$ kümesi neden h.s. değildir?
3. $\mathrm{Fin}$ ko-h.s. midir?
:::

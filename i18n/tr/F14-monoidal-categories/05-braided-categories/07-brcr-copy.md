---
title: Kopyalamak ve silmek
source: content/F14-monoidal-categories/05-braided-categories/07-brcr-copy.md
source_hash: "5b5a6945"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kümelerde bir elemanı kopyalayabiliriz, $x \mapsto (x, x)$, ve onu silebiliriz. Vektör uzaylarında $e_i \mapsto e_i \otimes e_i$ formülü bir tabanın vektörlerini kopyalar, ama onların toplamlarını kopyalamaz. Rastgele bir sayı için de “kopya” sözcüğü dikkat ister: bir paranın kopyası ikinci bir para değildir. Hangi kategorilerde her nesne için iyi bir kopyalama dönüşümü vardır?

## Doğal kopyalama çarpım demektir

@prop:hpfm-set-comonoid gereğince, sonlu çarpımları olan bir kategorinin çarpımının doğal bir kopyalama dönüşümü vardır. Fox'un bir teoremi bir karşıt verir: kopyalama doğalsa tensör çarpımı zaten baştan beri kategorik bir çarpımdır [@fox1976].

Kesin ifade için $\mathcal{C}$ bir simetrik monoidal kategori olsun. $I$ son nesne ise tek morfizma için $\varepsilon_A \colon A \to I$ yazarız ve şu iki dönüşümü elde ederiz:
$$ p = 1_A \otimes \varepsilon_B \colon A \otimes B \to A , \qquad q = \varepsilon_A \otimes 1_B \colon A \otimes B \to B , $$ {#eq:brcr-projections}
burada birim dönüşümleri yazılmamıştır.

::: theorem thm:brcr-fox (Fox teoremi)
Bir $\mathcal{C}$ simetrik monoidal kategorisi için aşağıdakiler denktir.

1. $I$ birim nesnesi son nesnedir ve bütün $A$ ve $B$ nesneleri için $A \otimes B$ nesnesi, @eq:brcr-projections içindeki $p$ ve $q$ dönüşümleriyle, $A$ ile $B$'nin bir çarpımıdır.
2. Her $A$ nesnesinin bir $(\Delta_A, \varepsilon_A)$ kodeğişmeli komonoid yapısı (@def:hpfm-comonoid) vardır ve şunlar sağlanır:
   - bütün $f \colon A \to B$ morfizmaları komonoid morfizmalarıdır: $\Delta_B \circ f = (f \otimes f) \circ \Delta_A$ ve $\varepsilon_B \circ f = \varepsilon_A$;
   - yapı $\otimes$ ile uyumludur: $\varepsilon_{A \otimes B} = \varepsilon_A \otimes \varepsilon_B$ ve $\Delta_{A \otimes B} = (1_A \otimes \sigma_{A, B} \otimes 1_B) \circ (\Delta_A \otimes \Delta_B)$;
   - $I$ üzerindeki yapı aşikârdır: $\varepsilon_I = 1_I$'dır ve $\Delta_I$, $I \to I \otimes I$ birim izomorfizmasıdır.

Bu durumda $\Delta_A$, $p \circ \Delta_A = 1_A = q \circ \Delta_A$ olan tek morfizmadır.
:::

::: proof
*Madde 2'den madde 1'e.* $I$ son nesnedir. Bir $\varepsilon_A \colon A \to I$ morfizması vardır ve $\varepsilon_I = 1_I$ ile $\varepsilon$'un doğallığı gereğince her $f \colon A \to I$, $f = \varepsilon_I \circ f = \varepsilon_A$ sağlar.

$f \colon T \to A$ ve $g \colon T \to B$ olsun. $h = (f \otimes g) \circ \Delta_T$ alırız. $\varepsilon$'un doğallığı ve kobirim yasası gereğince
$$ p \circ h = (f \otimes (\varepsilon_B \circ g)) \circ \Delta_T = f \circ (1_T \otimes \varepsilon_T) \circ \Delta_T = f , $$
olur ve aynı şekilde $q \circ h = g$ olur. Biriciklik için önce şunu hesaplarız:
$$ \begin{aligned} (p \otimes q) \circ \Delta_{A \otimes B} &= (1_A \otimes \varepsilon_B \otimes \varepsilon_A \otimes 1_B) \circ (1_A \otimes \sigma_{A, B} \otimes 1_B) \circ (\Delta_A \otimes \Delta_B) \\ &= (1_A \otimes \varepsilon_A \otimes \varepsilon_B \otimes 1_B) \circ (\Delta_A \otimes \Delta_B) = 1_{A \otimes B} . \end{aligned} $$ {#eq:brcr-fox-key}
Burada önce $\Delta$'nın uyumluluğunu, sonra $\sigma_{I, I} = 1$ ile $\sigma$'nın doğallığını, sonra da kobirim yasalarını kullandık. Şimdi $k \colon T \to A \otimes B$, $p \circ k = f$ ve $q \circ k = g$ sağlasın. $\Delta$'nın $k$ için doğallığı $(f \otimes g) \circ \Delta_T = (p \otimes q) \circ (k \otimes k) \circ \Delta_T = (p \otimes q) \circ \Delta_{A \otimes B} \circ k = k$ verir.

*Madde 1'den madde 2'ye.* $A \otimes B$'ye giden bir morfizma iki bileşeniyle, yani $p$ ve $q$ ile bileşkeleriyle verilir. $\Delta_A \colon A \to A \otimes A$'nın bileşenleri $1_A$ ve $1_A$ olsun. @eq:brcr-projections gereğince bu iki koşul kobirim yasalarıdır. Demek ki başka seçim yoktur.

- *Doğallık.* $\varepsilon$ için geçerlidir, çünkü $I$ son nesnedir. $f \colon A \to B$ için $p \circ (f \otimes f) = f \circ p$ ve $q \circ (f \otimes f) = f \circ q$ olur. Demek ki $(f \otimes f) \circ \Delta_A$ ve $\Delta_B \circ f$'nin her ikisinin de bileşenleri $f$ ve $f$'dir.
- *Kodeğişmelilik.* Doğallık ve @prop:brcr-unit gereğince $p \circ \sigma_{A, B} = \sigma_{I, B} \circ (\varepsilon_A \otimes 1_B) = q$ olur; burada $\sigma_{I, B}$, birimler yazılmadığında bir birim morfizmadır. Aynı şekilde $q \circ \sigma_{A, B} = p$ olur. Demek ki $\sigma_{A, A} \circ \Delta_A$'nın bileşenleri $1_A$ ve $1_A$'dır.
- *Kobirleşmelilik.* $A \otimes A \otimes A$'ya giden bir morfizma üç bileşenle verilir; bunları çarpanların ikisini silerek elde ederiz. Kobirim yasaları gereğince hem $(\Delta_A \otimes 1) \circ \Delta_A$ hem $(1 \otimes \Delta_A) \circ \Delta_A$ için üç bileşenin hepsi $1_A$'dır.
- *Uyumluluk.* $(1 \otimes \sigma_{A, B} \otimes 1) \circ (\Delta_A \otimes \Delta_B)$'nin, $A \otimes B$ nesnesi için olan $p$ ile bileşkesini alırız. Bu, $A, B, A, B$ çarpanlarının son ikisini siler. $\sigma$'nın doğallığı gereğince sonuç $(1_A \otimes \varepsilon_A) \Delta_A \otimes (1_B \otimes \varepsilon_B) \Delta_B = 1$'dir. Aynısı $q$ için de geçerlidir. Demek ki bu dönüşüm $\Delta_{A \otimes B}$'dir. $\varepsilon_{A \otimes B}$, $\varepsilon_I$ ve $\Delta_I$ için eşitlikler, hedefleri son nesne olduğundan geçerlidir: $I \otimes I \cong I$.
:::

Madde 2'den madde 1'e geçiş kobirim yasalarını, iki dönüşümün doğallığını, $\Delta_{A \otimes B}$ formülünü ve $\varepsilon_I = 1_I$ eşitliğini kullanır. Kobirleşmeliliği ya da kodeğişmeliliği kullanmaz, dolayısıyla bu ikisi geri kalanlardan çıkar.

$\mathsf{Vect}_K$ içinde $V \otimes W$ uzayı $V$ ile $W$'nin çarpımı değildir. Demek ki bütün vektör uzayları üzerinde kocebir yapılarının hiçbir seçimi hem doğal hem uyumlu değildir.

## Kopyalama doğal olmadığında

Şimdi kopyalama dönüşümlerini koruyor ve bir eşitlikten vazgeçiyoruz.

::: definition def:brcr-markov (Markov kategorisi)
Bir **Markov kategorisi** (Markov category), her $X$ nesnesinin, $\operatorname{copy}_X \colon X \to X \otimes X$ ve $\operatorname{del}_X \colon X \to I$ ile yazılan bir kodeğişmeli komonoid yapısı olan bir simetrik monoidal kategoridir. Bu yapı, @thm:brcr-fox içindeki madde 2'de olduğu gibi, $\otimes$ ile uyumludur ve $I$ üzerinde aşikârdır; ayrıca $\operatorname{del}$ doğaldır: her $f \colon X \to Y$ için $\operatorname{del}_Y \circ f = \operatorname{del}_X$. $\operatorname{copy}_Y \circ f = (f \otimes f) \circ \operatorname{copy}_X$ ise $f$ morfizmasına *deterministik* denir.
:::

Tanım, [@fritz2020] içindeki tanımdır. Fox teoremi gereğince $\otimes$, @eq:brcr-projections dönüşümleriyle, ancak ve ancak bütün morfizmalar deterministik ise kategorik bir çarpımdır.

::: example ex:brcr-coin (Sonlu kümeler ve rastgele dönüşümler)
Nesneler sonlu kümelerdir. Bir $f \colon X \to Y$ morfizması, elemanları $f(y \mid x) \ge 0$ olan ve her $x$ için $\sum_y f(y \mid x) = 1$ sağlayan bir matristir. $f(y \mid x)$ sayısı, girdi $x$ ise $y$'nin olasılığıdır. Bileşke, matrislerin çarpımıdır. $X = Y$ için bu bir [[stochastic-matrix|stokastik matristir]] (@def:stochastic-matrix). $X$ ile $X'$'nün tensör çarpımı $X \times X'$'dür ve elemanlar çarpılır: $(f \otimes f')(y, y' \mid x, x') = f(y \mid x) \, f'(y' \mid x')$. $\operatorname{copy}$ dönüşümü $x$'i 1 olasılıkla $(x, x)$'e, $\operatorname{del}$ ise her $x$'i $I$'nın tek noktasına gönderir. Silme doğaldır, çünkü sütunların toplamı 1'dir. Öbür eşitlikler, kümeler arasındaki dönüşümler için geçerli oldukları için geçerlidir.

Hilesiz bir para, sütunu $(\tfrac12, \tfrac12)$ olan $c \colon I \to \{h, t\}$ morfizmasıdır. $hh, ht, th, tt$ sırasıyla
$$ \operatorname{copy} \circ c = (\tfrac12, \, 0, \, 0, \, \tfrac12) , \qquad (c \otimes c) \circ \operatorname{copy}_I = (\tfrac14, \, \tfrac14, \, \tfrac14, \, \tfrac14) . $$
elde ederiz. Solda bir para atar ve sonucu iki kez yazarız. Sağda iki para atarız. Demek ki $c$ deterministik değildir (@fig:brcr-copy). İki sonuçtan birini silersek her iki dağılımdan da hilesiz bir para kalır. Demek ki iki bileşen bir ortak dağılımı belirlemez ve $\otimes$ kategorik bir çarpım değildir.
:::

::: figure fig:brcr-copy {fig=f14-brcr-copy width=0.95}
Kopyalama dönüşümünün doğallığı ve bozulması. Solda: deterministik bir $f$ için eşitlik. Nokta, kopyalama dönüşümüdür. Sağda: hilesiz bir para için iki taraf, $hh$, $ht$, $th$ ve $tt$ olasılıklarının tabloları olarak.
:::

::: check chk:brcr-copy
1. Bir paranın sütunu $(p, 1 - p)$'dir. Hangi $p$ için deterministiktir?
2. Her $K^n$ uzayı üzerinde böyle bir yapı alırsak, $K^n$ üzerindeki $\Delta(e_i) = e_i \otimes e_i$ dönüşümü $e_1 \mapsto e_1 + e_2$ morfizması için @thm:brcr-fox içindeki madde 2'nin hangi eşitliğini bozar?
3. Bir Markov kategorisinde $I$ son nesne midir?
:::

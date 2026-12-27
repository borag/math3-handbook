---
title: "Uzun tam dizi"
source: content/A10-homological-algebra/02-long-exact-sequences/02-lexh-sequence.md
source_hash: "d3f64bda"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Teorem

Bu kısımda $\mathcal{A}$ bir Abel kategorisidir. @prop:chcx-abelian gereğince komplekslerin bir kısa tam dizisi her derecede tamdır.

::: theorem thm:lexh-long-exact (Uzun tam dizi)
$0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$, $\mathcal{A}$'da komplekslerin bir kısa tam dizisi olsun. Şu dizi
$$ \cdots \to H^i(A) \xrightarrow{H^i(f)} H^i(B) \xrightarrow{H^i(g)} H^i(C) \xrightarrow{\ \delta\ } H^{i+1}(A) \xrightarrow{H^{i+1}(f)} H^{i+1}(B) \to \cdots $$ {#eq:lexh-long-exact}
tam olacak biçimde $\delta\colon H^i(C) \to H^{i+1}(A)$ morfizmaları vardır. Bu diziye **uzun tam kohomoloji dizisi** (long exact cohomology sequence), $\delta$'ya onun *bağlantı morfizması* denir.
:::

::: proof
Bir $X$ kompleksi için $d^i$ diferansiyeli bir $\bar d_X\colon X^i/B^i(X) \to Z^{i+1}(X)$ morfizması indükler. @eq:chcx-four-term gereğince çekirdeği $H^i(X)$, koçekirdeği $H^{i+1}(X)$'tir. Şu diyagramı ele alın:
$$ \begin{array}{ccccccccc} & & A^i/B^i(A) & \to & B^i/B^i(B) & \to & C^i/B^i(C) & \to & 0 \\ & & \downarrow \bar d_A & & \downarrow \bar d_B & & \downarrow \bar d_C & & \\ 0 & \to & Z^{i+1}(A) & \to & Z^{i+1}(B) & \to & Z^{i+1}(C) & & \end{array} $$ {#eq:lexh-diagram}
$f$ ve $g$ komplekslerin morfizmaları olduğundan diyagram değişmelidir. Üst satır üç $d^{i-1}$ morfizmasının koçekirdeklerinden, alt satır üç $d^{i+1}$ morfizmasının çekirdeklerinden oluşur. Demek ki, verilen dizinin $d^{i-1}$ ve $d^{i+1}$ diferansiyelleri için @eq:chcx-snake dizisinin iki ucu gereğince, satırlar tamdır. Burada $g$, $i$ derecesinde epi olduğundan üst satır $0$ ile biter; $f$, $i + 1$ derecesinde mono olduğundan alt satır $0$ ile başlar. Şimdi @eq:lexh-diagram için @thm:chcx-snake, @eq:lexh-long-exact dizisinin $H^i(A)$'dan $H^{i+1}(C)$'ye kadarki parçasını ve onun tamlığını verir. $i$ için ve $i + 1$ için olan parçalar, aralarındaki morfizmalar aynı olmak üzere, üç terimde örtüşür. @eq:lexh-long-exact dizisinin her terimi bu parçalardan birinin bir iç terimidir.
:::

::: lean thm:lexh-long-exact
:::

## Bağlantı morfizmasının formülü

Hesap yapmak için $\delta$'ya koçevrimler cinsinden ihtiyacımız vardır. $dc = 0$ olan bir $c\colon X \to C^i$ morfizmasının bir $[c]\colon X \to H^i(C)$ sınıfı vardır. $Z^i(C) \to H^i(C)$ epi olduğundan, bir örtüden sonra her $X \to H^i(C)$ morfizması bu biçimdedir.

::: proposition prop:lexh-delta-formula (Koçevrimler üzerinde bağlantı morfizması) {lean="none: the proof is long and is left to a later pass"}
$c\colon X \to C^i$, $dc = 0$ eşitliğini sağlasın. $p\colon Y \to X$ bir örtü olsun ve $b\colon Y \to B^i$ ile $a\colon Y \to A^{i+1}$ şunları sağlasın:
$$ gb = cp, \qquad fa = db . $$ {#eq:lexh-chase}
O zaman $da = 0$ ve $\delta[c]p = [a]$ olur. Her $c$ için böyle $p$, $b$ ve $a$ vardır ve bu eşitlikler $\delta$'yı belirler.
:::

::: proof
Önce, $fda = dfa = d^2b = 0$'dır ve $f$ monodur, dolayısıyla $da = 0$ olur. $b$'nin $B^i/B^i(B)$'deki sınıfı, $cp$'nin $C^i/B^i(C)$'deki sınıfına gider ve $\bar d_B$ onu $db = fa$'ya gönderir. Demek ki $b$'nin sınıfı ve $a\colon Y \to Z^{i+1}(A)$ morfizması, @eq:lexh-diagram için @eq:chcx-snake-rule kuralının varsayımını sağlar ve kural $\delta[c]p = [a]$ olduğunu söyler.

$g$ epi olduğundan @prop:chcx-covers gereğince $p$ ve $b$ vardır. O zaman $gdb = dcp = 0$'dır, dolayısıyla biricik bir $a$ için $db = fa$ olur. Son olarak, $\delta'$ aynı eşitlikleri sağlasın. O zaman her $c$ için $\delta'$ ile $\delta$, bir örtüden sonra, $[c]$ üzerinde aynıdır. $c$ olarak $Z^i(C)$'nin içermesini alın. Sınıfı epidir, dolayısıyla $\delta' = \delta$ olur.
:::

Modüllerin bir kategorisinde $X$, $R$'dir ve örtü gerekmez. Bir $c \in C^i$ koçevrimi bir $b \in B^i$'ye kaldırılır, onun $db$ diferansiyeli biricik bir $a \in A^{i+1}$'den gelir ve $\delta[c] = [a]$'dır. @fig:lexh-zigzag bu yolu gösterir. İçinde işaret yoktur.

::: figure fig:lexh-zigzag {fig=a10-lexh-zigzag width=0.95}
Bağlantı morfizmasının yolu. $C^i$'deki bir $c$ koçevrimiyle başlayın, geriye $b$'ye, aşağıya $db$'ye ve geriye $A^{i+1}$'deki $a$'ya gidin. $a$'nın sınıfı $\delta[c]$'dir.
:::

::: example ex:lexh-chase (Eksiksiz bir takip)
$0 \to \mathbb{Z}/2 \xrightarrow{2} \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$ tam dizisini, $0$ ve $1$ derecelerindeki $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$ kompleksiyle tensörleyin. Üç kompleks şunlardır:
$$ A\colon \mathbb{Z}/2 \xrightarrow{0} \mathbb{Z}/2, \qquad B\colon \mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4, \qquad C\colon \mathbb{Z}/2 \xrightarrow{0} \mathbb{Z}/2 , $$
İki derecede de $f(1) = 2$ ve $g(1) = 1$'dir. $H^0(B) = \{0, 2\}$ ve $H^1(B) = (\mathbb{Z}/4)/\{0, 2\}$'dir, öteki dört grup $\mathbb{Z}/2$'dir. Demek ki altı grubun hepsinin mertebesi $2$'dir.

$\delta$ için $C^0$'da $c = 1$ alın. $\mathbb{Z}/4$'te $b = 1$'e kaldırılır; o zaman $db = 2$ ve $2 = f(1)$'dir. Demek ki $a = 1$'dir ve $\delta$ bir izomorfizmadır. $b = 3$ kaldırmasıyla $db = 6 = 2$ ve aynı sınıfı buluruz. $H^0(f)$, $1$'i $2$'ye gönderir, dolayısıyla bir izomorfizmadır; $H^0(g)$, $2$'yi $0$'a gönderir. $H^1(f)$, $1$'i $2$'nin sınıfına, yani $0$'a gönderir ve $H^1(g)$ bir izomorfizmadır. Her dönüşümün çekirdeği bir öncekinin görüntüsüdür.
:::

## Doğallık

::: proposition prop:lexh-natural (Doğallık)
$(\alpha, \beta, \gamma)$, komplekslerin bir $0 \to A \to B \to C \to 0$ kısa tam dizisinden ikinci bir $0 \to A' \to B' \to C' \to 0$ kısa tam dizisine bir morfizma olsun. O zaman
$$ \delta' H^i(\gamma) = H^{i+1}(\alpha)\, \delta , $$
olur; dolayısıyla iki uzun tam dizi ve $H(\alpha)$, $H(\beta)$, $H(\gamma)$ üç ailesi değişmeli bir diyagram oluşturur.
:::

::: lean prop:lexh-natural
:::

@exr:lexh-natural ispatı ister. Beş lemmasıyla (@thm:chcx-five) birlikte, sık kullandığımız bir kural verir: $\alpha$, $\beta$ ve $\gamma$'dan ikisi kuazi izomorfizma ise üçüncüsü de öyledir (@exr:lexh-two-of-three).

## Bağlantı morfizmasının matrisi

Sonlu boyutlu vektör uzaylarının kompleksleri için takip, doğrusal cebirdir.

::: algorithm alg:lexh-delta (Bağlantı morfizmasının matrisi)
Girdi: bir cisim üzerindeki sonlu boyutlu vektör uzaylarının sınırlı komplekslerinin, matrislerle verilmiş bir kısa tam dizisi ve bir $i$ derecesi. Çıktı: $\delta\colon H^i(C) \to H^{i+1}(A)$'nın matrisi.

1. Sınıfları $H^i(C)$'nin bir tabanını oluşturan $c_1, \dots, c_m$ koçevrimlerini $C$'de, sınıfları $H^{i+1}(A)$'nın bir tabanını oluşturan $a_1, \dots, a_n$ koçevrimlerini $A$'da bulun.
2. Her $j$ için önce $gb = c_j$, sonra $fa = db$ denklemini çözün.
3. $a$'yı, $a_1, \dots, a_n$ ile $d_A^i$'nin sütunlarının bir bileşimi olarak yazın. $a_1, \dots, a_n$'nin katsayıları sonucun $j$ sütunudur.
:::

```go file=examples/A10/lexh/lexh.go region=delta
for j, c := range basisC {
    b, _ := Solve(s.G[i], c, p)
    a, _ := Solve(s.F[i+1], Apply(s.B.D(i), b, p), p)
    x, _ := Solve(columns(basisA, s.A.D(i), s.A.Dim(i+1)), a, p)
    for r := range basisA {
        delta[r][j] = x[r]
    }
}
```

Paket $\mathbb{F}_p$ üzerinde çalışır. Testleri @eq:lexh-long-exact dizisini $500$ rastgele kısa tam dizi için kontrol eder.

::: check chk:lexh-sequence
1. @prop:lexh-delta-formula önermesinde $db = 0$ ile $c = gb$ olsun. $\delta[c]$ nedir?
2. Bütün $i$'ler için $H^i(B) = 0$ olduğunu varsayın. Uzun tam dizi $H^i(C)$ ve $H^{i+1}(A)$ hakkında ne söyler?
3. @ex:lexh-chase örneğinde $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$ kompleksinin yerine $\mathbb{Z} \xrightarrow{1} \mathbb{Z}$ koyun. $\delta$ nedir?
:::

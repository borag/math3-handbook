---
title: L'nin gerçek sayıları
source: content/F9-forcing/11-descriptive-determinacy/06-dsdt-reals-of-l.md
source_hash: "4d150f75"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbf{V} = \mathbf{L}$ ise gerçek sayıların, açıkça yazabileceğimiz bir iyi sıralaması vardır. Bu iyi sıralama ne kadar karmaşıktır? Bu kısımda onun niceleyicilerini sayarız. Sonra onu, ölçülebilir olmayan basit bir küme kurmak için kullanırız. Bu kısım ZF içinde çalışır.

## Bir aşamayı kodlayan bir gerçek sayı

İki gerçek sayı $x, y \in \mathbf{L}$ bir $L_\delta$ aşamasında ortaya çıkar ve bu aşama hangisinin daha küçük olduğunu bilir. Aşama büyük bir kümedir, ama sayılabilir bir aşama tek bir gerçek sayıyla kodlanabilir.

$\sigma$, @thm:cstr-recognition içindeki cümle olsun. $\sigma^+$ da $\sigma$ ile @prop:gchl-order-absolute içindeki sonlu aksiyom listesinin tümel evetlemesi olsun; bu liste, $<_{\mathbf{L}}$ sıralamasının $\vartheta$ formülüne aittir. Bir $z$ gerçek sayısı $\omega$ üzerinde bir bağıntı kodlar: $z(\langle m, n \rangle) = 1$ ise $m \mathrel{E_z} n$ olsun. Kümeler teorisinin sabit bir formülünün $(\omega, E_z)$ yapısında yalnızca $\omega$ üzerinde niceleyicileri vardır. Bu yüzden “$(\omega, E_z) \models \varphi[i, j]$”, $z$ hakkında aritmetik bir önermedir.

::: theorem thm:dsdt-l-wellorder (Basit bir iyi sıralama)
1. $\mathcal{N} \cap \mathbf{L}$ kümesi $\Sigma^1_2$'dir. $\mathcal{N} \cap \mathbf{L}$ üzerindeki $x <_{\mathbf{L}} y$ bağıntısı $\Sigma^1_2$'dir.
2. $\mathbf{V} = \mathbf{L}$ ise $<_{\mathbf{L}}$, $\mathcal{N}$ kümesinin sıra tipi $\omega_1$ olan bir $\Delta^1_2$ iyi sıralamasıdır.
:::

::: proof
1. İddiamız şudur: $x <_{\mathbf{L}} y$ ancak ve ancak şu özellikleri taşıyan $z$ ve $r$ gerçek sayıları ile $i$ ve $j$ sayıları varsa sağlanır:

   - (a) $\omega$ üzerindeki $E_z$ bağıntısı iyi temelli ve genişlemelidir ve $\sigma^+$, $(\omega, E_z)$ içinde doğrudur;
   - (b) $r(0)$, $E_z$-elemanı olmayan elemandır ve her $k$ için $r(k + 1)$'in $E_z$-elemanları $r(k)$ ile $r(k)$'nin $E_z$-elemanlarıdır;
   - (c) $(\omega, E_z)$ içinde $i$ ve $j$ elemanları $\omega$'dan $\omega$'ya fonksiyonlardır; $r(k)$ ile $r(l)$'nin ikilisi ancak ve ancak $x(k) = l$ ise $i$'nin içindedir, ancak ve ancak $y(k) = l$ ise $j$'nin içindedir;
   - (d) $(\omega, E_z) \models \vartheta[i, j]$.

   *Düzey.* Yalnızca “iyi temelli” koşulu gerçek sayılar üzerinde bir niceleyici gerektirir: her $w \in \mathcal{N}$ için öyle bir $n$ vardır ki $w(n + 1) \mathrel{E_z} w(n)$ yanlıştır. Bu yüzden koşullar birlikte $\Pi^1_1$'dir ve $z$ ile $r$ üzerindeki niceleyiciyle $\Sigma^1_2$ elde ederiz. $\mathcal{N} \cap \mathbf{L}$ için $j$'yi ve (d)'yi dışarıda bırakırız.

   *Koşullar yeterlidir.* $\pi$, $(\omega, E_z)$ yapısının geçişken bir kümeye çöküşü olsun (@thm:tfr-mostowski). @thm:cstr-recognition gereğince bu küme bir $\delta$ için $L_\delta$'dır. (b) gereğince $\pi(r(k)) = k$, (c) gereğince de $\pi(i) = x$ ve $\pi(j) = y$ olur. Bu yüzden $x, y \in L_\delta$ olur ve $\vartheta^{L_\delta}(x, y)$ sağlanır. @prop:gchl-order-absolute gereğince $x <_{\mathbf{L}} y$ olur.

   *Koşullar gereklidir.* $x <_{\mathbf{L}} y$ olsun. Seçim aksiyomunun sağlandığı $\mathbf{L}$ içinde çalışırız. $\kappa$, $x, y \in L_\kappa$ olacak şekilde düzenli ve sayılamaz bir kardinal olsun. @prop:cstr-l-kappa, madde 2 gereğince $\sigma^+$ cümlesi $L_\kappa$ içinde doğrudur. $X$, $L_\kappa$'nın $x$'i, $y$'yi ve bunların geçişken kapanışlarının bütün elemanlarını içeren sayılabilir bir elemanter alt modeli olsun. @thm:gchl-condensation gereğince $X$'in çöküşü bir $L_\delta$'dır ve bu çöküş $x$ ile $y$'yi yerinden oynatmaz. $L_\delta$ aşaması sayılabilir ve sonsuzdur. $\omega$'dan $L_\delta$'ya birebir örten bir fonksiyon, $\in$ bağıntısını $\omega$ üzerinde bir $E_z$ bağıntısına geri taşır. Bu bize $z$, $r$, $i$ ve $j$'yi verir. (d) için @prop:gchl-order-absolute önermesini, $\sigma^+$ cümlesinin doğru olduğu $L_\delta$ içinde kullanırız.

2. @prop:gchl-order-basic gereğince bu bir iyi sıralamadır. Sıralama tam olduğu için $x <_{\mathbf{L}} y$ ancak ve ancak $x = y$ veya $y <_{\mathbf{L}} x$ ise yanlıştır. Bu yüzden tümleyen de $\Sigma^1_2$'dir ve bağıntı $\Delta^1_2$'dir. Madde 1'in ispatı gereğince her $x$ gerçek sayısı sayılabilir bir $L_\delta$ aşamasının içindedir. $x$'ten önceki bütün gerçek sayılar da $L_\delta$'nın içindedir, bu yüzden bunlar yalnızca sayılabilir çokluktadır. Başlangıç dilimleri sayılabilir olan sayılamaz bir iyi sıralamanın tipi $\omega_1$'dir.
:::

Bu neden $\Sigma^1_1$ vermez? “İyi temelli” sözü, gerçek sayılar üzerinde bir niceleyiciye mal olur. Bu koşul olmasaydı $(\omega, E_z)$, “ordinaller”den oluşan sonsuz azalan bir dizisi olan sahte bir aşama olabilirdi ve böyle bir yapı kendi gerçek sayıları hakkında yanlış şeyler söyleyebilir.

## Kötü davranan basit bir küme

::: proposition prop:dsdt-l-bad-set (Ölçülebilir olmayan basit bir küme)
$\mathbf{V} = \mathbf{L}$ olduğunu varsayalım. O zaman ölçülebilir olmayan ve Baire özelliğini taşımayan bir $\Delta^1_2$ kümesi $A \subseteq \mathcal{C}$ vardır.
:::

::: proof
$x \in \mathcal{C}$ ve sonlu bir $F \subseteq \omega$ kümesi için $x + F$, $F$'deki yerlerde bulunan bitleri değiştirirsek $x$'ten elde ettiğimiz dizi olsun. İki dizi yalnızca sonlu sayıda yerde farklıysa bu dizilere *denk* deriz; buna göre $x$'in sınıfı $\{x + F : F \subseteq \omega \text{ sonlu}\}$ kümesidir. $A$, sınıfların $<_{\mathbf{L}}$ sıralamasına göre en küçük elemanlarının kümesi olsun.

*Düzey.* $F_0, F_1, \dots$, $\omega$'nın sonlu alt kümelerinin hesaplanabilir bir listesi olsun. O zaman şu sağlanır:
$$ x \in A \iff \text{her } m \in \omega : \ \neg \, (x + F_m <_{\mathbf{L}} x) . $$ {#eq:dsdt-bad-set}
Bu, bir $\Delta^1_2$ bağıntısının önünde sayılar üzerinde bir niceleyicidir. @prop:dsdt-closure gereğince $A$, $\Delta^1_2$'dir.

*Kopyalar.* Sonlu $F$ için $A + F = \{x + F : x \in A\}$ olsun. Her sınıfın bir en küçük elemanı olduğundan, sayılabilir çokluktaki bu kümeler $\mathcal{C}$'yi örter. Bu kümeler ayrıktır: $x, x' \in A$ olmak üzere $x + F = x' + F'$ ise $x$ ile $x'$ denktir, bu yüzden $x = x'$ ve $F = F'$ olur.

*Ölçü.* $x \mapsto x + F$ dönüşümü, yeterince büyük her uzunluk için o uzunluktaki $[s]$ temel kümelerini kendi aralarında permüte eder. Bu yüzden $\mu$'yü korur. $A$ ölçülebilir olsaydı bütün $A + F$ kümelerinin ölçüsü aynı $c$ sayısı, bu ölçülerin toplamı da $1$ olurdu. Ama birbirine eşit sonsuz çokluktaki $c$ sayısının toplamı ya $0$ ya da sonsuzdur.

*Kategori.* $A$'nın Baire özelliğini taşıdığını varsayalım. $A$ birinci kategoriden olsaydı bütün kopyalar da birinci kategoriden olurdu, dolayısıyla $\mathcal{C}$ de öyle olurdu. Bu yüzden $A$ birinci kategoriden değildir ve öyle bir $s$ vardır ki $[s] \setminus A$ birinci kategoridendir. $k \ge \operatorname{len}(s)$ ve $F = \{k\}$ olsun. $x \mapsto x + F$ dönüşümü $[s]$'yi kendi üzerine örten olarak götürür. Bu yüzden $[s] \setminus (A + F)$ de birinci kategoridendir. $A$ ile $A + F$ ayrık olduğundan $[s]$, birinci kategoriden bu iki kümenin birleşimidir. Bu, @thm:baire-category ile çelişir.
:::

Böyle kümeleri seçim aksiyomundan biliyoruz: her sınıftan bir nokta seçin. Yeni olan, kimsenin seçim yapmak zorunda olmaması ve kümenin analitik kümelerin yalnızca bir düzey üstünde olmasıdır.

Demek ki @thm:dsdt-baire-property, ZFC içinde olabilecek en iyi sonuçtur. ZF tutarlıysa $\mathbf{V} = \mathbf{L}$ ile birlikte ZFC de tutarlıdır (@cor:cstr-v-equals-l). Bu yüzden ZF tutarlıysa ZFC, bütün $\Delta^1_2$ kümelerinin ölçülebilir olduğunu ispatlamaz; bu kümelerin hepsinin Baire özelliğini taşıdığını da ispatlamaz.

Mükemmel küme özelliği bir düzey daha önce bozulur.

::: proposition prop:dsdt-l-thin-set (Gödel)
$\mathbf{V} = \mathbf{L}$ olduğunu varsayalım. O zaman mükemmel alt kümesi olmayan sayılamaz bir $\Pi^1_1$ kümesi vardır.
:::

Fikir şudur: her elemanı tanımlanabilir olan bir $L_\delta$ aşaması tek bir gerçek sayıyla, yani o aşamada doğru olan cümlelerin kümesiyle kodlanabilir. Bu gerçek sayı bu türden *biricik* koddur, bu yüzden bir kod seçmek için niceleyiciye ihtiyacımız yoktur. Kodlar sayılamaz bir $\Pi^1_1$ kümesi oluşturur. Kodlardan oluşan mükemmel bir küme, @prop:dsdt-wo içindeki $\mathrm{WO}$ kümesini analitik yapardı. @exr:dsdt-coanalytic-thin ispatı adım adım verir.

::: check chk:dsdt-reals-of-l
1. @thm:dsdt-l-wellorder için verilen ispatın hangi kısmı, bir $x \notin \mathbf{L}$ gerçek sayısı için geçerli olmaz?
2. @prop:dsdt-l-bad-set içindeki $A$ kümesi her sınıftan tek bir nokta içerir. Bu küme sayılabilir midir?
3. Hiçbir iki noktası denk olmayan mükemmel bir $P \subseteq \mathcal{C}$ kümesi var mıdır? $\mathbf{V} = \mathbf{L}$ varsayımını kullanmayın.
4. $M$, ZFC ve $\mathbf{V} = \mathbf{L}$ için sayılabilir geçişken bir model, $c$ de $M$ üzerinde bir Cohen gerçek sayısı olsun. $x <_{\mathbf{L}} y$ için $\Sigma^1_2$ formülünü $M[c]$ içinde alın. Bu formül orada bütün gerçek sayıların bir iyi sıralaması mıdır?
:::

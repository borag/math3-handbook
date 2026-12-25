---
title: "Tam diziler ve iki yandan tam funktörler"
source: content/F6-category-theory/09-abelian-categories/05-abc-exact.md
source_hash: "2696d943"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım bir Abel kategorisindeki tam dizileri ve onları koruyan funktörleri tanımlar. Bir funktör tamlığı solda, sağda ya da iki yanda koruyabilir. Hom-funktörleri soldan tamdır ve sağdan tam olmaları gerekmez. Bir sağ eşlenik soldan tamdır, bir sol eşlenik sağdan tamdır.

## Tam diziler

$\mathcal{A}$ bir Abel kategorisi olsun; $f \colon A \to B$ ve $g \colon B \to C$, $g f = 0$ eşitliğini sağlasın. @thm:abc-coimage-image gereğince, $i \colon \operatorname{im} f \to B$ görüntü ve $e = \bar f q$ epi olmak üzere $f = i e$ olur. O zaman $g i e = 0$, dolayısıyla $g i = 0$ olur ve $i$, $j \colon \ker g \to B$ çekirdeği üzerinden $i = j w$ biçiminde çarpanlara ayrılır. $w$ bir izomorfizma olduğunda, yani $i$, $g$'nin bir çekirdeği olduğunda $A \to B \to C$ dizisi $B$'de tamdır. Birkaç morfizmadan oluşan bir dizi, içteki her nesnede tam olduğunda tamdır. $\mathsf{Mod}_R$'de bu $f(A) = \ker g$ demektir ve vektör uzayları için A2'nin [[exact-sequence|tam dizisidir]] (@def:quo-exact-sequence).

Bir [[short-exact-sequence|kısa tam dizi]], $0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$ biçiminde bir tam dizidir. $A$'daki tamlık $f$'nin mono olduğunu, $C$'deki tamlık $g$'nin epi olduğunu söyler; o zaman $B$'deki tamlık $f$'nin $g$'nin bir çekirdeği olduğunu söyler. @def:abc-abelian içindeki koşul 3 gereğince $g$ de $f$'nin bir koçekirdeğidir. Aynı biçimde $0 \to A \to B \to C$ ancak ve ancak $A \to B$, $B \to C$'nin bir çekirdeği ise tamdır; $A \to B \to C \to 0$ ancak ve ancak $B \to C$, $A \to B$'nin bir koçekirdeği ise tamdır. Üç örnek verelim.

1. *Sonlu değişmeli gruplar.* @fig:abc-exact içindeki resim $0 \to \mathbb{Z}/4 \to \mathbb{Z}/12 \to \mathbb{Z}/3 \to 0$ dizisini ve uçlardaki grupları $\mathbb{Z}/2$ olan iki diziyi gösterir. Sonlu grupların bir kısa tam dizisinde $|B| = |A| \, |C|$ olur, çünkü $C \cong B / f(A)$.
2. *Vektör uzayları.* $\mathsf{Vect}_K$'de her kısa tam dizi parçalanır: $B \cong A \oplus C$ (@prop:quo-split).
3. *Parçalanan diziler.* $A$ ve $C$ modülleri için $0 \to A \xrightarrow{i_1} A \oplus C \xrightarrow{p_2} C \to 0$ dizisi tamdır. A4'ün [[split-exact-sequence|parçalanan tam dizileri]] (@def:modh-split) ona izomorf olan dizilerdir (@thm:modh-split). $0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$ dizisi parçalanmaz, çünkü $\mathbb{Z}/4 \not\cong \mathbb{Z}/2 \oplus \mathbb{Z}/2$.

Paket, sonlu değişmeli gruplar arasındaki dönüşümlerden oluşan bir dizinin tamlığını, çekirdekleri ve görüntüleri listeleyerek test eder.

::: algorithm alg:abc-exact (Sonlu değişmeli grupların bir dizisinin tamlığı)
1. ardışık dönüşümlerin her $f_k \colon A_k \to A_{k + 1}$, $f_{k + 1} \colon A_{k + 1} \to A_{k + 2}$ çifti için:
2. | $I = \{f_k(x) : x \in A_k\}$ ve $N = \{y \in A_{k + 1} : f_{k + 1}(y) = 0\}$ olsun
3. | $I \ne N$ ise yanlış döndürün
4. doğru döndürün
:::

::: lean alg:abc-exact
:::

Adım 2, $f_k$'yi $A_k$'nin $|A_k|$ elemanına ve $f_{k + 1}$'i $A_{k + 1}$'in $|A_{k + 1}|$ elemanına uygular. Demek ki maliyet, matrislerin $O(|A_1| + \dots + |A_m|)$ kez uygulanmasıdır. Bir kısa tam dizi için ayrıca $f_1$'in mono ve $f_m$'nin epi olması gerekir; bunları `IsMono` ve `IsEpi` metotları test eder. Döngü şudur.

```go file=examples/F6/abelian/abelian.go region=exact
for k := 0; k+1 < len(fs); k++ {
    f, g := fs[k], fs[k+1]
    if !equalSets(f.Image(), g.Kernel()) { // im f = ker g in A_{k+1}
        return false
    }
}
```

## İki yandan tam funktörler

Bir [[additive-functor|toplamsal funktör]] sıfır morfizmalarını sıfır morfizmalarına gönderir, dolayısıyla $g f = 0$ olan bir diziyi $F(g) F(f) = 0$ olan bir diziye gönderir. Tamlığı koruması gerekmez.

::: definition def:abc-exact-functor (Soldan, sağdan ve iki yandan tam funktörler)
$F \colon \mathcal{A} \to \mathcal{B}$, Abel kategorileri arasında bir toplamsal funktör olsun. $\mathcal{A}$'nın her $0 \to A \to B \to C \to 0$ kısa tam dizisi için $0 \to F(A) \to F(B) \to F(C)$ dizisi tam ise $F$ bir **soldan tam funktör**dür (left exact functor). Böyle her dizi için $F(A) \to F(B) \to F(C) \to 0$ tam ise $F$ bir **sağdan tam funktör**dür (right exact functor). $F$ hem soldan hem sağdan tam ise, yani kısa tam dizileri kısa tam dizilere gönderiyorsa bir **iki yandan tam funktör**dür (exact functor).
:::

::: lean def:abc-exact-functor
:::

Soldan tam bir funktör her $0 \to A \to B \to C$ tam dizisini bir tam diziye gönderir. Gerçekten $A \to B \to \operatorname{im}(B \to C) \to 0$ kısa tamdır ve $\operatorname{im}(B \to C) \to C$ monodur. $0 \to A \to B \to B/A \to 0$ durumunun gösterdiği gibi soldan tam bir funktör monomorfizmaları korur. Demek ki $F(\operatorname{im}) \to F(C)$ monodur ve $F(B) \to F(C)$'nin çekirdeği $F(A)$'dır. Demek ki bir funktör ancak ve ancak çekirdekleri koruyorsa soldan tamdır. Dual olarak bir funktör ancak ve ancak koçekirdekleri koruyorsa sağdan tamdır.

::: theorem thm:abc-hom-left-exact (Hom-funktörleri soldan tamdır)
$\mathcal{A}$ bir Abel kategorisi ve $X$ bir nesne olsun. $0 \to A \xrightarrow{f} B \xrightarrow{g} C$ tam ise
$$ 0 \to \operatorname{Hom}(X, A) \xrightarrow{f_\ast} \operatorname{Hom}(X, B) \xrightarrow{g_\ast} \operatorname{Hom}(X, C) $$
değişmeli grupların bir tam dizisidir; burada $f_\ast(h) = f h$'dir. $A \xrightarrow{f} B \xrightarrow{g} C \to 0$ tam ise $0 \to \operatorname{Hom}(C, X) \xrightarrow{g^\ast} \operatorname{Hom}(B, X) \xrightarrow{f^\ast} \operatorname{Hom}(A, X)$ tamdır; burada $g^\ast(h) = h g$'dir. Demek ki $\operatorname{Hom}(X, -) \colon \mathcal{A} \to \mathsf{Ab}$ ve $\operatorname{Hom}(-, X) \colon \mathcal{A}^{\mathrm{op}} \to \mathsf{Ab}$ soldan tamdır.
:::

::: proof
$f_\ast$ ve $g_\ast$ dönüşümleri bilineerlik gereğince homomorfizmadır. $f$ mono olduğundan $f h = f h'$, $h = h'$ verir, dolayısıyla $f_\ast$ birebirdir. $g f = 0$ olduğundan $g_\ast f_\ast = 0$ olur, dolayısıyla $f_\ast$'ın görüntüsü $g_\ast$'ın çekirdeğinin içindedir. $h \colon X \to B$, $g h = 0$ eşitliğini sağlasın. $f$ morfizması $g$'nin bir çekirdeğidir, dolayısıyla bir $u \colon X \to A$ için $h = f u$ ve $h = f_\ast(u)$ olur. Demek ki $g_\ast$'ın çekirdeği $f_\ast$'ın görüntüsünün içindedir ve dizi tamdır.

İkinci önerme, birincisinin $\mathcal{A}^{\mathrm{op}}$ Abel kategorisi için olan hâlidir; orada $C \to B \to A \to 0$ ters çevrilince $0 \to C \to B \to A$ olur ve $\operatorname{Hom}_{\mathcal{A}^{\mathrm{op}}}(X, -) = \operatorname{Hom}_{\mathcal{A}}(-, X)$'tir. Bu, dualite ilkesidir (@thm:cat-duality).
:::

::: lean thm:abc-hom-left-exact
:::

İspat, çekirdeğin evrensel özelliğinin $\operatorname{Hom}(X, B)$'nin elemanları üzerinde okunmasıdır. Çekirdek bir limit olduğundan bu, @thm:lim-hom-preserves teoreminden de çıkar. $\operatorname{Hom}(X, -)$ funktörünün sağdan tam olması gerekmez. @fig:abc-left-exact içindeki resim $\operatorname{Hom}(\mathbb{Z}/2, -)$'yi bir kısa tam diziye uygular ve @exr:abc-hom-not-right-exact ayrıntıları kontrol eder.

::: figure fig:abc-left-exact {fig=f6-abc-left-exact width=0.9}
$\operatorname{Hom}(\mathbb{Z}/2, -)$ funktörü $0 \to \mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/2 \to 0$'ın tamlığını sol uçta korur, ama sağ uçta korumaz. Solda: dönüşümleri $2$ ve $2$ modülünde indirgeme olan $0 \to \mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/2 \to 0$ kısa tam dizisi. Sağda: $\operatorname{Hom}(\mathbb{Z}/2, -)$ altındaki görüntüsü $0 \to 0 \to 0 \to \mathbb{Z}/2 \to 0$'dır, çünkü bir $\mathbb{Z}/2 \to A$ dönüşümü, $A$'nın $2a = 0$ olan bir $a$ elemanıdır. $0 \to 0 \to 0 \to \mathbb{Z}/2$ dizisi tamdır, ama $0 \to \mathbb{Z}/2$ dönüşümü örten değildir. Program $2a = 0$ olan $a$ elemanlarını, $-50$ ile $50$ arasındaki tam sayılar içinde $\mathbb{Z}$'de ve $\mathbb{Z}/2$'de bulur ve son dönüşümün görüntüsünün $2$ elemandan $1$'ini içerdiğini kontrol eder.
:::

## Eşlenikler ve tamlık

::: proposition prop:abc-adjoint-exact (Eşlenikler bir yandan tamdır)
$F \colon \mathcal{A} \to \mathcal{B}$ ve $G \colon \mathcal{B} \to \mathcal{A}$, Abel kategorileri arasında $F \dashv G$ olan toplamsal funktörler olsun. O zaman $G$ soldan tam, $F$ sağdan tamdır.
:::

::: proof
$G$ funktörü bir [[right-adjoint|sağ eşleniktir]], dolayısıyla bütün limitleri korur (@thm:adj-preserves-limits). $g \colon B \to C$'nin bir çekirdeği, $g$ ile $0$'ın bir eşitleyicisidir ve $G(0) = 0$'dır. Demek ki $G$, $g$'nin bir çekirdeğini $G(g)$'nin bir çekirdeğine gönderir. $0 \to A \to B \to C$ tam ise $A \to B$, $B \to C$'nin bir çekirdeğidir. Demek ki $G(A) \to G(B)$, $G(B) \to G(C)$'nin bir çekirdeğidir ve $0 \to G(A) \to G(B) \to G(C)$ tamdır. $F$ için olan önerme bunun dualidir ve @exr:abc-prove-adjoint onu ayrıntılı yazar.
:::

::: lean prop:abc-adjoint-exact
:::

Üç örnek verelim.

1. *Tensör ve Hom.* $\mathsf{Ab}$ üzerinde $- \otimes B \dashv \operatorname{Hom}(B, -)$'dir (@exr:adj-kan). Demek ki $- \otimes B$ sağdan tamdır ve $\operatorname{Hom}(B, -)$, @thm:abc-hom-left-exact teoreminin de gösterdiği gibi soldan tamdır. $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$'a uygulanan $- \otimes \mathbb{Z}/2$ funktörü $\mathbb{Z}/2 \xrightarrow{0} \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$ verir. Bu tamdır, ama birinci dönüşüm birebir değildir, dolayısıyla $- \otimes \mathbb{Z}/2$ soldan tam değildir.
2. *$2$ modülünde indirgeme.* $\mathsf{Ab}$'den $\mathsf{Vect}_{\mathbb{F}_2}$'ye $A \mapsto A/2A$ funktörü içermenin sol eşleniğidir, çünkü $A$'dan $2V = 0$ olan bir $V$ grubuna giden her homomorfizma $2A$ üzerinde sıfırdır. Demek ki sağdan tamdır. $- \otimes \mathbb{Z}/2$'ye izomorftur ve birinci örnek onun soldan tam olmadığını gösterir.
3. *Skalerleri unutmak.* $U \colon \mathsf{Mod}_R \to \mathsf{Ab}$ unutkan funktörünün sol eşleniği $A \mapsto R \otimes A$, sağ eşleniği $A \mapsto \operatorname{Hom}(R, A)$'dır. Demek ki $U$ hem soldan hem sağdan tamdır, yani iki yandan tamdır. Bu, doğrudan kontrolle uyuşur: modüllerin çekirdekleri ve görüntüleri, gruplarınınkilerdir.

Abel kategorilerinin bir denkliği iki yandan tamdır, çünkü hem bir sol hem bir sağ eşleniktir. @prop:eqv-ab-zmod içindeki $\mathsf{Ab} \to \mathsf{Mod}_{\mathbb{Z}}$ funktörü bunun bir örneğidir. @sec:abc-embedding kısmının sonundaki bağlantı, $\operatorname{Hom}(P, -)$'nin iki yandan tam olduğu $P$ modüllerinin adını verir.

::: check chk:abc-exact
1. $0 \to \mathbb{Z}/3 \xrightarrow{4} \mathbb{Z}/12 \xrightarrow{1} \mathbb{Z}/4 \to 0$ tam mıdır? Burada $4$, $x \mapsto 4x$ demektir ve $1$, $4$ modülünde indirgemedir.
2. $\operatorname{Hom}(\mathbb{Z}/3, -)$'yi soru 1'deki diziye uygulayın. Sonuç sağda tam mıdır?
3. $\mathsf{Ab}$ üzerindeki $A \mapsto A \oplus A$ funktörü iki yandan tam mıdır?
:::

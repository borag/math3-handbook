---
title: "Çekirdek temel bileşenleri"
source: content/C5-data-analysis/11-kernel-methods/06-krn-kpca.md
source_hash: "2e532cec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 3, merkezlenmiş verinin temel bileşenlerini $X_c X_c^{\mathsf T}$ Gram matrisinden buldu (@prop:eym-gram-trick). Çekirdek hilesi, etiketler olmadan, bir öznitelik uzayında temel bileşenler verir.

## Öznitelik uzayında merkezleme

$\varphi$, $k$ çekirdeğinin bir iç çarpım uzayına giden bir öznitelik dönüşümü, örneğin $\mathcal{H}_k$'ye giden $\varphi(x) = k(\cdot, x)$ olsun. $\bar\varphi = \frac1n \sum_i \varphi(x_i)$ öznitelik ortalaması, $\tilde\varphi_i = \varphi(x_i) - \bar\varphi$ ise merkezlenmiş öznitelikler olsun. $J = I - \frac1n \mathbf{1} \mathbf{1}^{\mathsf T}$, Bölüm 1'in merkezleme matrisi olsun.

::: definition def:krn-kpca (Çekirdek temel bileşenleri)
$K$, $x_1, \dots, x_n$'nin Gram matrisi ve $K_c = J K J$ olsun. $\mu_1 \ge \mu_2 \ge \dots \ge 0$ ve ortonormal $u_j$ ile $K_c = \sum_j \mu_j u_j u_j^{\mathsf T}$ olsun. $\mu_j > 0$ olan her $j$ için, $i$ noktasına $j$ bileşeni üzerinde $t_{ij} = \sqrt{\mu_j} \, u_{ij}$ skorunu veren yönteme **çekirdek temel bileşenler analizi** (kernel principal component analysis) denir.
:::

::: lean def:krn-kpca
:::

::: proposition prop:krn-centring (Öznitelik uzayında temel bileşenler)
1. $(K_c)_{il} = \langle \tilde\varphi_i, \tilde\varphi_l \rangle$'dir, dolayısıyla $K_c$ pozitif yarı tanımlıdır.
2. $\mu_j > 0$ için $v_j = \mu_j^{-1/2} \sum_i u_{ij} \tilde\varphi_i$ olsun. $v_j$'ler ortonormaldir, $\sum_i \langle \tilde\varphi_i, v_j \rangle \tilde\varphi_i = \mu_j v_j$ ve $\langle \tilde\varphi_i, v_j \rangle = t_{ij}$'dir.
:::

::: proof
Madde 1 için $\langle \varphi(x_i) - \bar\varphi, \varphi(x_l) - \bar\varphi \rangle$'yi açın. Bu, $r_i = \frac1n \sum_s K_{is}$ satır ortalamaları ve onların ortalaması $r$ ile $K_{il} - r_i - r_l + r$'dir ve $(J K J)_{il}$ elemanıdır. Vektörlerin bir Gram matrisi, @prop:krn-closure önermesinin 1. maddesi gereğince pozitif yarı tanımlıdır.

Madde 2 için, $c \in \mathbb{R}^n$ ile $T c = \sum_i c_i \tilde\varphi_i$ ve $T^{\mathsf T} v$, elemanları $\langle \tilde\varphi_i, v \rangle$ olan vektör olsun. Madde 1 $T^{\mathsf T} T = K_c$ demektir ve $v_j = \mu_j^{-1/2} T u_j$'dir. O zaman $\langle v_j, v_l \rangle = (\mu_j \mu_l)^{-1/2} u_j^{\mathsf T} K_c u_l$ olur; bu, $j = l$ ise 1, değilse 0'dır. Ardından $T^{\mathsf T} v_j = \mu_j^{-1/2} K_c u_j = \sqrt{\mu_j} \, u_j$ olur; bu, skorların vektörüdür. Son olarak $\sum_i \langle \tilde\varphi_i, v_j \rangle \tilde\varphi_i = T T^{\mathsf T} v_j = \sqrt{\mu_j} \, T u_j = \mu_j v_j$ olur.
:::

::: lean prop:krn-centring
:::

Demek ki $v_j$, merkezlenmiş özniteliklerin kovaryansının $n$ katı olan $v \mapsto \sum_i \langle \tilde\varphi_i, v \rangle \tilde\varphi_i$ dönüşümünün, özdeğeri $\mu_j$ olan bir özvektörüdür. Bu, @alg:eym-pca algoritmasındaki gibi, öznitelik uzayında temel bileşenler analizidir ve öznitelikler olmadan hesaplanmıştır. Varyansların toplamı $\operatorname{tr} K_c / n$'dir ve $j$ bileşeni $\mu_j / \operatorname{tr} K_c$ payını açıklar. Yeni bir $x$ noktası $\langle \varphi(x) - \bar\varphi, v_j \rangle$ skorunu alır; bu, $k(x, x_i)$ sayılarının bir bileşimidir.

::: algorithm alg:krn-kpca (Çekirdek temel bileşenleri)
Girdi: $K$ Gram matrisi, bileşen sayısı $q$.
1. $r_i \leftarrow \frac1n \sum_l K_{il}$, $\; r \leftarrow \frac1n \sum_i r_i$, $\; (K_c)_{il} \leftarrow K_{il} - r_i - r_l + r$
2. $(\mu_j, u_j) \leftarrow$ $K_c$'nin en büyük $q$ özikilisi; her $u_j$'nin mutlak değerce en büyük elemanı pozitif
3. $\mu_1, \dots, \mu_q$'yu ve $t_{ij} = \sqrt{\mu_j} \, u_{ij}$ skorlarını döndürün
:::

`kernel` paketinin `KPCA` fonksiyonu algoritmayı Bölüm 1'in Jacobi özdeğer çözücüsüyle izler.

## Açılan halkalar

@fig:krn-kpca içindeki resim, algoritmayı halkaların 300 noktasına, etiketleri olmadan uygular. 1 genişlikli Gauss çekirdeğiyle en büyük özdeğerler $\mu_1 = 41.64$, $\mu_2 = 34.55$ ve $\mu_3 = 28.66$'dır ve birinci bileşen $\operatorname{tr} K_c$'nin $\%16.7$'sini açıklar. Birinci skor iç halkada $[0.036, 0.588]$, dış halkada $[-0.441, -0.279]$ içindedir. Demek ki bir skorun işareti halkaları ayırır; olağan temel bileşenler bunu yapamaz, çünkü onlar düzlemin bir dönmesidir. 3 genişliğiyle çekirdek halkaları daha kaba bir ölçekte görür ve ilk iki skor onları yine iki çember olarak çizer.

::: figure fig:krn-kpca {fig=c5-krn-kpca width=0.95}
Simüle edilmiş halkaların 300 noktası, ilk iki çekirdek temel bileşeni üzerinde; iç halka dolu, dış halka içi boş. Etiketler kullanılmamıştır. (a) 1 genişlikli Gauss çekirdeği: birinci bileşen bütün iç halkada pozitif, ince bir ilmek oluşturan bütün dış halkada negatiftir. (b) Genişlik 3: dış halka büyük bir çember, iç halka onun içinde küçük bir çember oluşturur.
:::

Özniteliklerin bir bileşimi hiçbir noktanın özniteliği olmayabilir. $\varphi(z)$'si ona yakın olan bir $z$ noktası bulmak ters görüntü problemidir ve çekirdek temel bileşenleri gürültüyü giderirken ortaya çıkar.

::: check chk:krn-kpca
1. $K_c \mathbf{1} = 0$ olduğunu gösterin. Bu, her bileşenin skorlarının ortalaması hakkında ne söyler?
2. Doğrusal çekirdek için çekirdek temel bileşenleri Bölüm 3'ünkilerle nasıl karşılaştırılır?
3. 1 genişliği için ilk iki özdeğer 41.64 ve 34.55'tir. Birincisi $\%16.7$ açıklıyorsa ikisi birlikte $\operatorname{tr} K_c$'nin ne kadarlık payını açıklar?
:::

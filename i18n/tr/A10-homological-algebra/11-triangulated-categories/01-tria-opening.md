---
title: "Çekirdekler nereye gitti?"
source: content/A10-homological-algebra/11-triangulated-categories/01-tria-opening.md
source_hash: "87a4327d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Artık mono olmayan bir mono

$\mathsf{K}(\mathcal{A})$ homotopi kategorisinin nesneleri $\mathsf{Ch}(\mathcal{A})$'nınkilerle aynıdır, ama homotop morfizmalar onda eşittir. Çekirdek, koçekirdek ve tamlık kavramlarından hangileri ayakta kalır?

::: example ex:tria-opening (2 ile çarpma)
$2\colon \mathbb{Z} \to \mathbb{Z}$'yi $0$ derecesindeki komplekslerin bir morfizması olarak okuyun. $P$ konisi, $-1$ ve $0$ derecelerindeki $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$ kompleksidir. $\pi\colon P \to \mathbb{Z}[1]$ izdüşümü $-1$ derecesinde birim dönüşümdür.

$0$'dan bir $f\colon P \to \mathbb{Z}[1]$ morfizmasına bir homotopi, tek bir $s\colon P^0 \to \mathbb{Z}$ tam sayısıdır ve $f^{-1} = 2s$ olduğunu söyler. Dolayısıyla $\pi$, $0$'a homotop değildir, çünkü $1 = 2s$'nin çözümü yoktur. Ama $2\pi$, $s = 1$ ile $0$'a homotoptur. $\mathsf{K}(\mathsf{Ab})$'de şunlar geçerlidir:
$$ \pi \neq 0, \qquad 2[1] \circ \pi = 0 . $$
Dolayısıyla $2[1]$, $\mathsf{K}(\mathsf{Ab})$'de mono değildir; $2\colon \mathbb{Z} \to \mathbb{Z}$ de değildir.
:::

@fig:tria-opening iki morfizmayı ve homotopiyi gösterir.

Aynı biçimde $\mathbb{Z} \to \mathbb{Z}/2$, $\mathsf{K}(\mathsf{Ab})$'de epi değildir. Sonraki kısım, $\mathsf{K}(\mathcal{A})$'daki her mononun bir direkt toplam teriminin içermesi olduğunu gösterir. Demek ki orada bir morfizmanın çekirdeği yalnızca bu çekirdek bir direkt toplam terimi olarak ayrılıyorsa vardır ve @exr:tria-semisimple, $\mathsf{K}(\mathsf{Ab})$'nin bir Abel kategorisi olmadığını gösterir.

## Geriye ne kalır

Koni, koçekirdeğin yerini tutar. @eq:lexh-hom-into gereğince, $\mathsf{K}(\mathcal{A})$'da $gf = 0$ olan bir $g\colon B \to W$ morfizması $\operatorname{cone}(f)$'ye genişler. Genişletme biricik değildir, çünkü $gf$'den $0$'a giden homotopiye bağlıdır. Koni, bir kaydırmadan sonra, çekirdeğin de yerini tutar: $fe = 0$ olan bir $e\colon W \to A$ morfizması $\operatorname{cone}(f)[-1] \to A$ üzerinden çarpanlara ayrılır.

Demek ki artık kısa tam dizilerimiz yoktur, ama $A \to B \to \operatorname{cone}(f) \to A[1]$ üçgenlerimiz vardır. Bunlar döner (@thm:lexh-rotation) ve $\operatorname{Hom}(W, -)$ funktörleri onlardan uzun tam diziler yapar (@cor:lexh-hom-sequence). Verdier böyle özellikleri aksiyom olarak aldı [@verdier1996]. Bu aksiyomları sağlayan bir kategori, birçok ispatta bir Abel kategorisinin yerini alabilir.

::: check chk:tria-opening
1. $k$ bir cisim olsun. Vektör uzaylarının, $0$ derecesindeki kompleksler olarak okunan bir $f\colon V \to W$ monosu $\mathsf{K}(\mathsf{Vect}_k)$'de mono mudur?
2. $\mathbb{Z} \to \mathbb{Z}/2$'nin $\mathsf{K}(\mathsf{Ab})$'de epi olmadığını gösterin. (İpucu: $\mathbb{Z}/2$'den iki terimli bir komplekse giden bir morfizma bulun.)
3. Hangi $n$ tam sayıları için $\mathsf{K}(\mathsf{Ab})$'de $n\pi = 0$ olur?
:::

---
title: "Simetrik grubun temsilleri"
source: content/A8-representations-of-finite-groups/08-symmetric-group/index.md
source_hash: "e7e9367c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 4, $S_4$'ün beş indirgenemez karakterini buldu ve onlara $1$, $\operatorname{sgn}$, $\chi_2$, $\chi_3$ ve $\chi_3'$ adlarını verdi (@sec:ctab-opening). Bu adlar yalnızca karakterleri bulduğumuz sırayı kaydeder. $S_{10}$ grubunun $42$ indirgenemez karakteri vardır ve orada bu tür adlar işe yaramaz. $S_n$'nin her indirgenemez karakterine bir ad veren bir kural ve karakteri adından hesaplamanın bir yolu var mıdır? $S_n$'nin sınıfları $n$'nin bölüntüleriyle eşleşir, dolayısıyla indirgenemez karakterlerin sayısı bölüntülerin sayısıdır. @fig:symr-opening $4$'ün beş bölüntüsünü kutu satırları olarak, her birini $S_4$'teki sınıfıyla birlikte gösterir. Bu bölüm her bölüntüye bir indirgenemez karakter bağlar.

::: figure fig:symr-opening {fig=a8-symr-opening width=0.95}
Young diyagramları olarak $4$'ün beş bölüntüsü; her birinin altında devir tipi o bölüntü olan bir permütasyon ve bu permütasyonun $S_4$'teki sınıfının büyüklüğü vardır. $(4)$ diyagramı $4$-devirlerin, $(1, 1, 1, 1)$ diyagramı birim elemanın yerini tutar. Bölüm her diyagrama $S_4$'ün bir indirgenemez karakterini bağlar.
:::

Araç, her $\lambda$ bölüntüsü için bir $M^\lambda$ permütasyon modülüdür. $S_n$ grubu, $\{1, \dots, n\}$'yi büyüklükleri $\lambda_1, \lambda_2, \dots$ olan satırlara ayırma yolları üzerinde etki eder ve $M^\lambda$ bu etkinin permütasyon temsilidir. $\xi^\lambda$ karakterini hesaplamak kolaydır, ama bu karakter indirgenemez değildir. Bölüm 6'nın Mackey formülü, $\varepsilon$ işaret ve $\lambda'$ eşlenik bölüntü olmak üzere, $\xi^\lambda$ ile $\varepsilon\xi^{\lambda'}$'nın tam olarak bir ortak indirgenemez karakteri olduğunu gösterir. Ona $\chi^\lambda$ deriz. $\xi^\lambda$'nın öteki indirgenemez bileşenlerini, bölüntüler üzerinde bir kısmi sıralama olan baskınlık sıralaması denetler. Böylece Gram-Schmidt yöntemi $\xi^\lambda$'ları $S_n$'nin tablosuna dönüştürür. Son kısım $\chi^\lambda$'ları $A_n$'ye kısıtlar. Bölüm 9 her $\chi^\lambda$ için bir modül kurar ve derecesini hesaplar. Bir Go paketi sınıfları listeler, $\xi^\lambda$'ları hesaplar ve $S_5$ ile $S_6$'nın tablolarını bulur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $S_n$'nin sınıflarını saymak ve bir merkezleyenin $z_\lambda$ mertebesini hesaplamak;
- Young diyagramlarını çizmek, eşlenik bölüntüleri bulmak ve bölüntüleri baskınlık sıralamasında karşılaştırmak;
- $M^\lambda$ Young permütasyon modülünü kurmak ve karakterini, sabit kalan tabloitleri sayarak hesaplamak;
- $\xi^\lambda$ ile $\varepsilon\xi^{\lambda'}$'nın tam olarak bir ortak indirgenemez karakteri, $\chi^\lambda$, olduğunu ve bunların $S_n$'nin bütün indirgenemez karakterleri olduğunu ispatlamak;
- küçük $n$ için $S_n$'nin tablosunu Gram-Schmidt yöntemiyle hesaplamak;
- $S_n$'nin indirgenemez karakterlerini $A_n$'ye kısıtlamak.

## Ön koşullar

A3'ten bir permütasyonun devir tipi (@def:alt-cycle-type), $S_n$'de eşleniklik (@thm:alt-conjugacy), sınıfların büyüklükleri (@prop:alt-class-size) ve $A_n$'de ayrılan sınıflar (@prop:alt-class-split) gerekir. Bölüm 1'den işaret temsili (@prop:rgal-sign-standard) gerekir. Bölüm 3'ten karakterlerin iç çarpımı (@def:chor-inner-product), ortogonallik bağıntıları (@thm:chor-orthogonality), $\langle \chi, \chi \rangle = 1$ testi (@thm:chor-irreducibility) ve indirgenemez karakterlerin sayımı (@cor:chor-sum-squares) gerekir. Bölüm 5'ten indüklenmiş karakterler (@thm:indr-induced-character), Frobenius karşılıklılığı (@thm:indr-frobenius-reciprocity), indüklenmiş aşikâr karakter (@prop:indr-induced-perm), çarpım formülü (@prop:indr-push-pull) ve iki kat geçişli etkiler (@thm:indr-doubly-transitive) gerekir. Bölüm 6'dan çift yan kümeler (@def:mck-double-coset), örgüleme sayıları (@cor:mck-intertwining) ve indeksi $2$ olan bir alt gruba kısıtlama (@cor:mck-index-two) gerekir. D1'den bir tam sayının bölüntüleri ve eşlenik bölüntüler gerekir.

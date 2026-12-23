---
title: "Üçgenlenmiş kategoriler"
source: content/A10-homological-algebra/11-triangulated-categories/index.md
source_hash: "2734405f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Homotop morfizmalar eşit sayıldığında çekirdeklerden ve tam dizilerden geriye ne kalır? Bir mono bile mono olmaktan çıkabilir (@fig:tria-opening).

::: figure fig:tria-opening {fig=a10-tria-opening width=0.9}
$2\colon \mathbb{Z} \to \mathbb{Z}$'nin konisinden çıkan $\pi$ izdüşümü ve onun iki katı. Solda: hiçbir $s$ tam sayısı $2s = 1$ eşitliğini sağlamaz, dolayısıyla $\pi$ homotopi kategorisinde $0$ değildir. Sağda: $s = 1$, $2s = 2$ eşitliğini sağlar, dolayısıyla orada $2\pi = 0$ olur.
:::

Çekirdekler kaybolur, ama üçgenler kalır. Bu bölüm onları aksiyom olarak alır ve Bölüm 12'nin türetilmiş kategori için gerek duyduğu bölüm kategorilerini kurar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- dört aksiyomu ifade etmek ve onları homotopi kategorisi için açık formüllerle kontrol etmek;
- bir üçgenin uzun tam dizilerini kullanmak ve üçüncü nesnesini izomorfizma farkıyla bulmak;
- bileşkesi alınabilen iki morfizmanın sekizyüzlüsünü yazmak;
- çatılarla hesap yapmak ve bir çatının ne zaman sıfır olduğuna karar vermek;
- üçgenlenmiş bir kategorinin bir alt kategoriye göre bölüm kategorisini oluşturmak ve hangi nesnelerin sıfır olduğunu söylemek;
- bir koninin neden bir funktör olmadığını açıklamak ve bir kolimitin yerine bir teleskop kullanmak.

## Ön koşullar

Bölüm 2'den koniyi ve döndürülmesini (@def:lexh-cone, @thm:lexh-rotation), Bölüm 1'den de homotopi kategorisini bilmeniz gerekir. F6'dan toplamsal kategorileri (@def:abc-additive), eşlenik funktörleri ve Yoneda lemmasını kullanırız. İki yerde @cor:resl-complex-projective ve @thm:drvf-lim kullanılır.

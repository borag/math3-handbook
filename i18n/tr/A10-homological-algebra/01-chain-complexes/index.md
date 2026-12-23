---
title: "Zincir kompleksleri ve homoloji"
source: content/A10-homological-algebra/01-chain-complexes/index.md
source_hash: "cca3e6cf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Türevi, tek değişkenli polinomlar üzerinde doğrusal bir dönüşüm olarak alın. Rasyonel sayılar üzerinde her polinom bir türevdir ve yalnızca sabitlerin türevi $0$'dır. Üç elemanlı $\mathbb{F}_3$ cismi üzerinde $x^3$'ün türevi $3x^2 = 0$'dır ve türevi $x^2$ olan hiçbir polinom yoktur. @fig:chcx-derivative iki durumu da gösterir. Elemanların adlarını unuttuğumuzda, iki uzay arasındaki bir dönüşüm neyi hatırlar?

::: figure fig:chcx-derivative {fig=a10-chcx-derivative width=0.95}
Tek terimliler üzerinde $x^n \mapsto n x^{n-1}\,dx$ türevi. Solda: $\mathbb{Q}$ üzerinde yalnızca $1$ sabiti $0$'a gider ve sağdaki her tek terimliye ulaşılır. Sağda: $\mathbb{F}_3$ üzerinde $1, x^3, x^6, \dots$ tek terimlileri $0$'a gider ve $x^2\,dx$, $x^5\,dx$, $x^8\,dx$ ve sonrakilere ulaşılmaz. Renkli noktalar kohomolojidir.
:::

Bir kompleks, arka arkaya iki adımın $0$ verdiği bir dönüşümler dizisidir. Bu bölüm herhangi bir Abel kategorisindeki komplekslerin kategorisini ve komplekslerin bir morfizmasının hiçbir şey kaybetmediğini söylemenin iki yolunu kurar. Biri, her toplamsal funktörün koruduğu homotopidir. Öteki, kohomoloji üzerinde bir izomorfizma olmaktır ve birçok funktör bunu bozar. İkisi arasındaki boşluk bu kitabın konusudur: türetilmiş funktörler onun yüzünden vardır. Bölüm ayrıca kitabın işaretlerini belirler ve bunların bir tablosuyla biter.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kompleksin kohomolojisini elle ve Smith normal biçimiyle hesaplamak;
- bir diyagram lemmasını herhangi bir Abel kategorisinde, örtülerle yapılan bir takiple ispatlamak;
- bir homotopi bulmak ve bir kompleksin büzülebilir olduğunu göstermek için bir homotopi kullanmak;
- bir homotopi denkliğini bir kuazi izomorfizmadan ayırt etmek ve hangi funktörlerin hangisini koruduğunu söylemek;
- bir kompleksi kaydırmak ve kesmek; Hom kompleksinin, tensör çarpımının ve toplam kompleksin diferansiyellerini doğru işaretlerle yazmak;
- bir toplam kompleksin asiklik olduğunu satırlarından göstermek.

## Ön koşullar

F6, Bölüm 9'dan [[additive-category|toplamsal kategorilere]] ve [[abelian-category|Abel kategorilerine]] (@def:abc-abelian) ve bunlardaki tamlığa ihtiyacınız vardır. A6, Bölüm 2'den modüllerin [[chain-complex|zincir komplekslerine]] ve bunların [[homology-of-complex|homolojisine]] (@def:exsq-chain-complex), A6, Bölüm 5 ve 6'dan ise modüllerin tensör çarpımına ve [[tensor-hom-adjunction|tensör-Hom eşlenikliğine]] (@thm:hadj-adjunction) ihtiyacınız vardır. Smith normal biçimi A4, Bölüm 9'dadır (@thm:snf-smith).

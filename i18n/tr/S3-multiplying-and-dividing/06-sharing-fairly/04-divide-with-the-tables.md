---
title: Çarpım tablosuyla bölün
source: content/S3-multiplying-and-dividing/06-sharing-fairly/04-divide-with-the-tables.md
source_hash: "5837a318"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her seferinde gerçek çilekleri paylaştırmanız gerekmez. $24 \div 6$ işlemini bulmak için şunu sorun: “Kaçlık 6 grup 24 eder?” 6'nın çarpım tablosu $4 \times 6 = 24$ der, yer değiştirince de $6 \times 4 = 24$ olur. Demek ki $24 \div 6 = 4$.

4, 6 ve 24 sayıları, @fig:shr-family içindeki gibi dört işlemlik bir işlem ailesi oluşturur:

$$6 \times 4 = 24, \quad 4 \times 6 = 24, \quad 24 \div 6 = 4, \quad 24 \div 4 = 6$$

::: figure fig:shr-family {fig=s3-shr-family width=0.75}
Üstte 24, altta 4 ve 6 bulunan bir işlem üçgeni ve onun dört işlemi.
:::

::: proposition prop:shr-tables (Bölme, çarpmanın ters işlemidir)
$6 \times 4 = 24$ ise $24 \div 6 = 4$ ve $24 \div 4 = 6$ olur. Bölmek için çarpım tablosundaki bir işlemde eksik çarpanı bulun.
:::

::: proof (Neden işe yarar)
$6 \times 4 = 24$, 6 grubun her birinde 4 olduğunda toplamın 24 ettiğini söyler. Bu yüzden 24'ü 6 gruba paylaştırdığınızda her grupta 4 olur. 24'ü dörderli gruplara ayırdığınızda da 6 grup elde edersiniz.
:::

::: example ex:shr-legs-of-stools (Taburelerin ayakları)
Canan, birkaç taburede toplam 27 ayak sayıyor. Her taburenin 3 ayağı var. Kaç tabure vardır? $27 \div 3$: 3'ün tablosundaki hangi işlem 27'yi verir? $9 \times 3 = 27$. Demek ki 9 tabure vardır.
:::

::: pitfall pit:shr-wrong-table (Doğru tabloyu kullanın)
Eren, $35 \div 5$ için $5 \times 5 = 25$ diye düşünür ve durur. Ama 25, 35 değildir. 5'in tablosunda devam edin: $6 \times 5 = 30$, $7 \times 5 = 35$. Demek ki $35 \div 5 = 7$.
:::

## Oyun: Bir köşeyi saklayın

Çarpım tablolarının işlem üçgenleriyle oynanan, iki kişilik bir oyun. Bir oyuncu bir üçgeni kaldırır ve bir köşesini başparmağıyla kapatır. Öteki oyuncu saklı sayıyı söyler ve onu gösteren bir işlem de söyler, örneğin “$32 \div 4 = 8$”. Doğruysa kartı alır. @fig:shr-game, bir köşesi kapatılmış iki üçgeni gösteriyor.

::: figure fig:shr-game {fig=s3-shr-game width=0.7}
Bir köşeyi saklayın: (a) 32 çarpımı kapalı; (b) 7 çarpanı kapalı.
:::

::: check chk:shr-tables
1. 3, 8 ve 24 sayılarının işlem ailesindeki dört işlemi yazın.
2. $42 \div 7$ ve $42 \div 6$ işlemlerini yapın.
3. $36 \div 4$ ve $45 \div 9$ işlemlerini yapın.
:::

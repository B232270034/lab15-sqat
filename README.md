# Лаборатори 15 · Git workflow, PR review ба CI

**Ц.Мөнхжин · B232270034 · F.CSA313 · Ганцаарчилсан хувилбар**

```text
openjdk version "17.0.21.1" 2026-11-17
OpenJDK Runtime Environment Temurin-17.0.21.1+2 (build 17.0.21.1+2)
OpenJDK 64-Bit Server VM Temurin-17.0.21.1+2 (build 17.0.21.1+2, mixed mode, sharing)
Apache Maven 3.9.9
Maven home: /usr/share/maven
Java version: 17.0.21.1, vendor: Eclipse Adoptium, runtime: /home/munkhjin/Documents/Codex/2026-12-18/en-2/work/jdk
Default locale: en, platform encoding: UTF-8
OS name: "linux", version: "6.12.115+deb13.1-amd64", arch: "amd64", family: "unix"
```

## 1. Main салбарын хамгаалалт

[Эхний build](https://github.com/B232270034/lab15-sqat/actions/runs/50318929885) амжилттай дууссаны дараа main дээр дараах дүрмийг идэвхжүүлэв.

- Өөрчлөлт бүр pull request-ээр орно. Ганцаарчилсан горимд шаардлагатай зөвшөөрлийн тоо 0.
- build шалгалт заавал тэнцэнэ. Салбар main-ийн хамгийн сүүлийн өөрчлөлтийг агуулсан байна.
- Дүрэм админд мөн үйлчилнэ. Force push болон салбар устгахыг хориглосон.

[Шууд push хийсэн туршилт](results/direct-push-rejected.txt)-ын дараа локал туршилтын commit-ийг буцаав.

```text
remote: error: GH006: Protected branch update failed for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
```

## 2–3. Үржүүлэх, хуваах ба review

[PR #1](https://github.com/B232270034/lab15-sqat/pull/1) · [AI review](review-ai.md) · [Засварын тайлбар](https://github.com/B232270034/lab15-sqat/pull/1#issuecomment-7843908261)

[Анхны 4 тест](results/mvn-verify-start.txt) дээр зургаан тест нэмэхэд [10 тест](results/mvn-verify-pr1.txt) тэнцсэн. −7 / 2 үйлдлийн үр дүн −3 байгаа нь бутархай хэсгийг тэг рүү тасалж байгааг харуулна. AI шалгалтын дараа [11 тест](results/mvn-verify-pr1-review.txt) тэнцэв.

| Олдвор | Checklist-ийн чиглэл | Шийдвэр ба үндэслэл |
|---|---|---|
| Хуваагчийг сөрөг байхад хоригловол тест илрүүлэхгүй. | Зөв байдал, BVA | Зассан. 7-г −1 ба 1-д хуваахад −7 ба 7 гарахыг шалгав. |
| Алдааны төрөл зөв ч мессеж өөр байж болно. | Тестүүд | Зассан. assertThrows-ийн буцаасан алдааны мессежийг “0-д хуваах боломжгүй” утгатай тулгав. |
| [Хоёр сөрөг тооны үржвэр](https://github.com/B232270034/lab15-sqat/pull/1#discussion_r4993090713) | Тестүүд | Саналыг хүлээн авч −3 × −4 = 12 болохыг шалгав. Ингэснээр үр дүнгийн тэмдгийг баталгаажуулсан. |
| [Хуваагдагч тэг байх тохиолдол](https://github.com/B232270034/lab15-sqat/pull/1#discussion_r4993091903) | Зөв байдал, BVA | Саналыг хүлээн авч 0 / 5 = 0 болохыг шалгав. Зөвхөн хуваагч тэг үед алдаа гарах ёстой. |

[Өөрийн review](https://github.com/B232270034/lab15-sqat/pull/1#pullrequestreview-6430332086)-ийн дараа [13 тест](results/mvn-verify-pr1-self-review.txt) тэнцэж, [GitHub build](https://github.com/B232270034/lab15-sqat/actions/runs/50630359604) амжилттай дуусав.

Эхний хоёр саналыг AI review-ээр илрүүлж, хоёуланг нь хэрэгжүүлсэн. Дараагийн хоёр асуултыг AI-ийн тусламжтайгаар боловсруулж, өөрийн review-д оруулсан. Хэрэггүй гэж няцаасан санал 0/2 буюу 0% байв. Хоёрхон саналтай, бие даасан хөндлөнгийн үнэлгээгүй тул энэ үзүүлэлтийг лекцийн 25%-тай шууд харьцуулахад хангалтгүй.

## 4. [PR #2](https://github.com/B232270034/lab15-sqat/pull/2) · percentOf үйлдэл ба CI

| Хувилбар | Логийн гол мөр | Үр дүн |
|---|---|---|
| [Зориудын зөрчил](results/pr2-1-checkstyle.txt) | `You have 6 Checkstyle violations.` | MethodName 1, NeedBraces 1, WhitespaceAround 4 |
| [Хэв маягийг зассан](results/pr2-2-coverage.txt) | `lines covered ratio is 0.70, but expected minimum is 0.80` | 13 тест тэнцсэн ч шинэ аргын гурван мөр ажиллаагүй. |
| [Тест нэмсэн](results/pr2-3-green.txt) | `All coverage checks have been met.` · `BUILD SUCCESS` | 16 тест тэнцэж, хэв маягийн зөрчил 0 болов. |

GitHub Actions — [Checkstyle улаан](https://github.com/B232270034/lab15-sqat/actions/runs/50630411867) → [JaCoCo улаан](https://github.com/B232270034/lab15-sqat/actions/runs/50630473699) → [Бүх шалгалт ногоон](https://github.com/B232270034/lab15-sqat/actions/runs/50630518359)

[PR #2-ын өөрийн review](https://github.com/B232270034/lab15-sqat/pull/2#pullrequestreview-6430402504)-ээр томьёо болон гурван тестийн хүлээгдэж буй утгыг шалгав.

Эхний хувилбарт Percent_Of нэр, if-ийн дутуу хаалт, үржих болон хуваах оператор тус бүрийн хоёр талын зай зөрчил үүсгэв. Maven эхлээд validate шатанд Checkstyle ажиллуулдаг. Энэ шатанд build зогссон тул JaCoCo агентын initialize, Surefire-ийн test, хамралт шалгах verify шатанд хүрээгүй. Эцсийн хувилбарт 1/8 нь 12.5%, −1/4 нь −25%, хуваарь тэг үед 0 болохыг шалгав.

## Дүгнэлт

Эхний арван тест тэнцсэн ч хуваагч сөрөг байхад гарах үр дүнг нэг ч тест шалгаагүй байв. Кодыг уншиж шалгахад алдааны мессежийг бас орхигдуулсан нь харагдав. Тэгийн хоёр хөрш утгыг шалгаснаар хуваагчийг шалгах нөхцөл буруу өөрчлөгдвөл тест илрүүлэх боломжтой болсон. Checkstyle нэг илэрхийлэл доторх дөрвөн зайны зөрчлийг тус тусад нь заалаа. Бүх тест тэнцсэн үед ч JaCoCo хамралт 70 хувь болсныг хэмжиж, 80 хувийн босгоос доогуур байгааг илрүүлэв. Хэв маяг болон тестийг тусдаа жижиг өөрчлөлтөөр засахад алдаа бүрийн шалтгааныг нэг удаагийн ажиллуулалтаар ялгаж чадсан. Курсын төсөлдөө ийм жижиг PR ашиглаж, автомат шалгалт тэнцсэн ч хязгаарын утга болон алдааны нөхцөлийг review үеэр давхар шалгана.

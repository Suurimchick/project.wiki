<html>
<body>
<!--StartFragment--><p style="box-sizing: border-box; margin-top: 0px !important; margin-bottom: 16px; color: rgb(31, 35, 40); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">#<a href="https://github.com/AlexLesnykh/project/wiki/%D0%93%D0%B5%D0%BD%D0%B5%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D0%B8%D0%B4%D0%B5%D0%B9#%D1%84%D0%B8%D0%B7%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%B0%D1%8F-%D0%BC%D0%BE%D0%B4%D0%B5%D0%BB%D1%8C-%D0%BE%D0%BF%D0%B8%D1%81%D1%8B%D0%B2%D0%B0%D1%8E%D1%89%D0%B0%D1%8F-%D1%82%D0%B5%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B2%D0%BE%D0%B4%D1%8B" style="box-sizing: border-box; background-color: transparent; color: var(--fgColor-accent, var(--color-accent-fg)); text-decoration: underline; text-underline-offset: 0.2rem;">Физическая модель описывающая течение воды.</a></p><div class="markdown-heading" style="box-sizing: border-box; position: relative; color: rgb(31, 35, 40); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h1 class="heading-element" style="box-sizing: border-box; font-size: 2em; margin: 24px 0px 16px; font-weight: var(--base-text-weight-semibold, 600); line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid var(--borderColor-muted, var(--color-border-muted));">Особенности выявления и анализа требований к ПП</h1><a id="user-content-особенности-выявления-и-анализа-требований-к-пп" class="anchor" aria-label="Permalink: Особенности выявления и анализа требований к ПП" href="https://github.com/AlexLesnykh/project/wiki/%D0%9C%D0%BE%D0%B4%D0%B5%D0%BB%D1%8C-%D0%B6%D0%B8%D0%B7%D0%B5%D0%BD%D0%BD%D0%BE%D0%B3%D0%BE-%D1%86%D0%B8%D0%BA%D0%BB%D0%B0#%D0%BE%D1%81%D0%BE%D0%B1%D0%B5%D0%BD%D0%BD%D0%BE%D1%81%D1%82%D0%B8-%D0%B2%D1%8B%D1%8F%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D1%8F-%D0%B8-%D0%B0%D0%BD%D0%B0%D0%BB%D0%B8%D0%B7%D0%B0-%D1%82%D1%80%D0%B5%D0%B1%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B9-%D0%BA-%D0%BF%D0%BF" style="box-sizing: border-box; background-color: transparent; color: var(--fgColor-accent, var(--color-accent-fg)); text-decoration: underline; float: left; padding-right: 4px; margin: auto; line-height: 1; position: absolute; top: 25.2969px; left: -28px; display: flex; width: 28px; height: 28px; border-radius: 6px; opacity: 1; justify-content: center; align-items: center; transform: translateY(calc(-50% - 0.3rem)); text-underline-offset: 0.2rem;"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
№ | Особенности выявления и анализа требований к ПП | Наличие свойства в модели
-- | -- | --
1 | Простота и легкость идентификации требований, их известность | Нет
2 | Возможность предварительного определения требований на ранних этапах разработки | Да
3 | Необходимость частого внесения изменений в требования в процессе разработки | Нет
4 | Обязательная проверка требований | Да
5 | Необходимость демонстрации функционала ПП для проверки соответствия концепции проекта | Да
6 | Зависимость уровня сложности системы от пакета сформированных требований | Да
7 | Возможность определения функциональных свойств ПП на раннем этапе формулирования требований | Да

<p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 0px !important; color: rgb(31, 35, 40); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">RAD - модель с максимальной оценкой.</p><!--EndFragment-->
</body>
</html>#[Физическая модель описывающая течение воды.](https://github.com/AlexLesnykh/project/wiki/%D0%93%D0%B5%D0%BD%D0%B5%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D0%B8%D0%B4%D0%B5%D0%B9#%D1%84%D0%B8%D0%B7%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%B0%D1%8F-%D0%BC%D0%BE%D0%B4%D0%B5%D0%BB%D1%8C-%D0%BE%D0%BF%D0%B8%D1%81%D1%8B%D0%B2%D0%B0%D1%8E%D1%89%D0%B0%D1%8F-%D1%82%D0%B5%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B2%D0%BE%D0%B4%D1%8B)

Особенности выявления и анализа требований к ПП
№	Особенности выявления и анализа требований к ПП	Наличие свойства в модели
1	Простота и легкость идентификации требований, их известность	Нет
2	Возможность предварительного определения требований на ранних этапах разработки	Да
3	Необходимость частого внесения изменений в требования в процессе разработки	Нет
4	Обязательная проверка требований	Да
5	Необходимость демонстрации функционала ПП для проверки соответствия концепции проекта	Да
6	Зависимость уровня сложности системы от пакета сформированных требований	Да
7	Возможность определения функциональных свойств ПП на раннем этапе формулирования требований	Да
Коэффициент = 0.8

Каскадная	V-образная	Прототипирование	Спиральная	RAD	Инкрементная
Баллы	2	2	5	5	5	6
Квалификация команды разработчиков
№	Квалификация команды разработчиков	Наличие свойства в модели
1	Знание проблем предметной области проекта большинством разработчиков	Нет
2	Знание технологии предметной области большинством разработчиков	Нет
3	Владение инструментарием, используемым в проекте, большинством разработчик	Да
4	Постоянство ролей участников проекта в процессе разработки	Да
5	Возможность обучения разработчиков проекта в процессе его выполнения	Да
6	Большая значимость для разработчиков проекта структуры ПП по сравнению с его гибкостью	Да
7	Строгое отслеживание менеджером проекта прогресса сотрудников в команде	Нет
8	Важность оперативного распределения ресурсов	Нет
9	Приемлемость командой проекта равноправного анализа состояния проекта, допустимость менеджмента со стороны заказчика	Нет
Коэффициент = 1

Каскадная	V-образная	Прототипирование	Спиральная	RAD	Инкрементная
Баллы	3	4	4	3	5	4
Участие пользователей в реализации программного проекта
№	Участие пользователей в реализации программного проекта	Наличие свойства в модели
1	Ограниченность присутствия в жизненном цикле проекта	Да
2	Знание возможностей системы	Нет
3	Обязательность ознакомления с проблемами предметной области проекта	Нет
4	Вовлеченность во все фазы жизненного цикла проекта	Нет
5	Предоставление заказчику возможности отслеживания хода выполнения проекта	Нет
Коэффициент = 0.2

Каскадная	V-образная	Прототипирование	Спиральная	RAD	Инкрементная
Баллы	5	5	0	4	2	3
Сложность проекта
№	Сложность проекта	Наличие свойства в модели
1	Направленность проекта на разработку нового продукта	Нет
2	Необходимость системной интеграции ПП с существующей инфраструктурой	Нет
3	Позиционирование ПП как расширение существующей системы	Нет
4	Стабильность финансирования проекта на всем протяжении жизненного цикла	Нет
5	Длительная эксплуатация продукта в организации	Нет
6	Необходимость обеспечения высокой надежности ПП	Да
7	Возможность непредвиденного изменения ПП на этапе сопровождения	Нет
8	Обязательность соблюдения графика работ	Нет
9	Обеспечение "прозрачности" интерфейсных модулей	Да
10	Доступность повторно используемых компонентов	Да
11	Достаточность ресурсов	Да
Коэффициент = 0.9

Каскадная	V-образная	Прототипирование	Спиральная	RAD	Инкрементная
Баллы	6	5	4	5	4	3
Оценка моделей по группам критериев
Каскадная	V-образная	Прототипирование	Спиральная	RAD	Инкрементная
Баллы	11	11.1	11.6	12.3	13	12.1
RAD - модель с максимальной оценкой.
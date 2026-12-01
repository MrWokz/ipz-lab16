# Лабораторна робота №16. Патерн Decorator

**Мета:** динамічно розширювати поведінку об'єктів без зміни їхнього класу.

Сцена: `Assets/Lab16_Decorator/Scenes/Lab16_Decorator.unity` (об'єкт `Sword` із `Lab16Demo`).

## Що реалізовано
- `Weapons.cs` — `IWeapon`, `BasicSword`, базовий `WeaponDecorator`, декоратори `FireDecorator`, `IceDecorator`, `PoisonDecorator`. У Console приклад із методички: `Sword attack! / ...and adds fire damage! / ...and slows the enemy!`.
- Візуальний ефект: колір меча змінюється залежно від увімкнених декораторів.
- **Самостійна робота:** `Armor.cs` — `BaseArmor`, `MagicShieldDecorator`, `RegenerationDecorator`; перемикачі в UI вмикають/вимикають кожен декоратор, захист і відновлення HP перераховуються.

## Переваги та недоліки
- (+) комбінація ефектів у будь-якому порядку без вибуху кількості підкласів; базовий код не змінюється.
- (−) довгі ланцюжки важче налагоджувати; важливий порядок обгортання.

## Як відкрити
Відкрити теку проєкту в Unity Hub (**Unity 6.3 LTS, 6000.3.29f1**), відкрити сцену з теки `Assets/Lab16_Decorator/Scenes` і натиснути **Play**.

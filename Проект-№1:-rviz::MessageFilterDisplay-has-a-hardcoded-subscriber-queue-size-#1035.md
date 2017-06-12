# Проект по C++ СПбАУ 1 курс, Казначеев Дмитрий
## Постановка цели и задач:
Цель: избавиться от hardcoded параметра в классе rviz::MessageFilterDisplay.
Поставленные и решенные задачи:
1. Прочитать документацию rviz и понять структуру MessageFilterDisplay и наследуемых от него дисплеев-плагинов в rviz
2. Разобраться в устройстве классов tf::MessageFilter и rviz::Subscriber — классов, задействующих hardcoded параметр размера очереди, равный 10.
3. Использовать систему хранения и передачи параметров в проекте, чтобы решить первоначальную проблему.
4. Проверить наследников класса MessageFilterDisplay (то есть каждый плагин визуализации), чтобы убедиться, что при наследовании не возникает проблем.
## Описание готового решения:
* В файле src/rviz/message_filter_display.h создан параметр queue_size_property_ вида IntProperty, и добавлена функция, вызываемая при обновлении размера очереди. Также параметр, который был задан вручную, теперь запрашивает метод getInt() у объекта-параметра.
* В файле src/rviz/default_plugin/effort_display.h также добавлена поддержка параметра размера очереди.
## Порядок сборки и тестирования:
Первоначальная сборка:
1. Установить ROS из исходников на сайте ros.org ([инструкция](http://wiki.ros.org/kinetic/Installation/Source))
2. В созданном workspace заменить содержимое папки src/rviz/src/ на содержимое этого репозитория (в формате pull request подразумевается, что файлы из этого репозитория уже включены в проект)
3. Собрать проект:

`./src/catkin/bin/catkin_make_isolated --install -DCMAKE_BUILD_TYPE=Release`
4. Настроить workspace:

`source ~/%WORKSPACE%/install_isolated/setup.bash`

Сборка **rviz** и тестирование:
1. Отдельно собрать rviz:
`catkin_make -DCATKIN_WHITELIST_PACKAGES="rviz"`
2. Запустить тесты:
`catkin_make run_tests_rviz`

За тестирование длины очереди отвечает пакет тестов QueueSizeProperty. 

Результаты тестов можно найти:
* В логах тестирования в консоли 
* В файле`~/%WORKSPACE%/build/test_results/rviz/gtest-queue_size_test.xml`
Welcome to the AspWebGenSample wiki!

Здесь будет подробно описано по шагам как с нуля создать проект:
1. Запустить Visul Studio 2017
2. Создать проект ASP.NET Веб-приложение (.Net Framework 4.5.2)
![Создание проекта](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/1.png)
3. Выбрать Веб-формы
![2.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/2.png)
4. В решении создать отдельную папку AspWebGen для проектов из репозитория https://github.com/NATKazakhstan/AspWebGen
![3.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/3.png)
5. Добавить в решение проекты
![4.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/4.png)
6. Список необходимых проектов:
![5.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/5.png)
7. Должно получится примерно так:
![6.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/6.png)
8. Теперь необходимо добавить в свой созданный проект ссылки на проекты AspWebGen
![7.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/7.png)
9. Проставить все галочки
![8.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/8.png)
10. Добавить ссылку на Microsoft.JScript
![9.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/9.png)
11. Добавить ссылку на файл Nat.Tools.dll
![9-2.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/9-2.png)
12. В проект добавить Классы LINQ to SQL
![10.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/10.png)
13. Файл назвать DB.dbml
![11.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/11.png)
14. Зайти в управление пакетами NuGet
![12.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/12.png)
15. Найти и установить Ext.Net 2.5.3.1, при необходимости консолидировать ссылки nuget пакеты
![13.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/13.png)
16. В файл Web.Config в раздел configSections добавить секции:
```xml
    <sectionGroup name="Nat.SqlDbInitializer" type="Nat.SqlDbInitializer.DbInitializerSectionGroup, Nat.SqlDbInitializer, Version=1.0.0.0, Culture=neutral, PublicKeyToken=11c252a207597415">
      <section name="DbInitializer" type="Nat.SqlDbInitializer.DbInitializerSection, Nat.SqlDbInitializer, Version=1.0.0.0, Culture=neutral, PublicKeyToken=11c252a207597415" />
    </sectionGroup>
    <sectionGroup name="Nat.Initializer" type="Nat.Web.Tools.Initialization.InitializerSectionGroup, Nat.Web.Tools, Version=1.0.0.0, Culture=neutral, PublicKeyToken=11c252a207597415">
      <section name="Initializer" type="Nat.Web.Tools.Initialization.InitializerSection, Nat.Web.Tools, Version=1.0.0.0, Culture=neutral, PublicKeyToken=11c252a207597415" />
    </sectionGroup>
    <sectionGroup name="Nat.WebReportManager" type="Nat.Web.ReportManager.ReportInitializerSectionGroup, Nat.Web.ReportManager, Version=1.0.0.0, Culture=neutral, PublicKeyToken=11c252a207597415">
      <section name="ReportInitializer" type="Nat.Web.ReportManager.ReportInitializerSection, Nat.Web.ReportManager, Version=1.0.0.0, Culture=neutral, PublicKeyToken=11c252a207597415" />
    </sectionGroup>
```
![14.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/14.png)
17. В файл Web.Config в раздел configuration добавить секцию и заполнить своими данными:
```xml
  <connectionStrings>
    <add name="DefaultConnectionString" connectionString="Data Source=.\sqlexpress2014;Initial Catalog=Sample;Integrated Security=True" />
  </connectionStrings>
```
![14-2.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/14-2.png)
18. В файл Web.Config в раздел runtime добавить секции
```xml
    <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
      <dependentAssembly>
        <assemblyIdentity name="Stimulsoft.Base" publicKeyToken="ebe6666cba19647a" culture="neutral" />
        <bindingRedirect oldVersion="2009.1.400.0-2017.2.0.0" newVersion="2017.2.1.0" />
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="Stimulsoft.Controls" publicKeyToken="ebe6666cba19647a" culture="neutral" />
        <bindingRedirect oldVersion="2009.1.400.0-2017.2.0.0" newVersion="2017.2.1.0" />
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="Stimulsoft.Database" publicKeyToken="ebe6666cba19647a" culture="neutral" />
        <bindingRedirect oldVersion="2009.1.400.0-2017.2.0.0" newVersion="2017.2.1.0" />
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="Stimulsoft.Editor" publicKeyToken="ebe6666cba19647a" culture="neutral" />
        <bindingRedirect oldVersion="2009.1.400.0-2017.2.0.0" newVersion="2017.2.1.0" />
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="Stimulsoft.Report" publicKeyToken="ebe6666cba19647a" culture="neutral" />
        <bindingRedirect oldVersion="0.0.0.0-2017.2.1.0" newVersion="2017.2.1.0" />
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="Stimulsoft.Report.Web" publicKeyToken="ebe6666cba19647a" culture="neutral" />
        <bindingRedirect oldVersion="2009.1.400.0-2017.2.0.0" newVersion="2017.2.1.0" />
      </dependentAssembly>
    </assemblyBinding>
```
![15.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/15.png)
19. В файл Web.Config в раздел runtime добавить секции
```xml
    <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
      <dependentAssembly>
        <assemblyIdentity name="Ext.Net" culture="neutral" publicKeyToken="2e12ce3d0176cd87" />
        <bindingRedirect oldVersion="0.0.0.0-2.5.3.31243" newVersion="2.5.3.31243" />
      </dependentAssembly>
    </assemblyBinding>
```
![15-2.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/15-2.png)
20. В файл Web.Config в раздел configuration добавить секции
```xml
  <Nat.SqlDbInitializer>
    <DbInitializer connectionStringName="DefaultConnectionString"></DbInitializer>
  </Nat.SqlDbInitializer>
  <Nat.Initializer>
    <Initializer>
      <initializerClasses>
        <add className="Nat.SqlDbInitializer.DbInitializer, Nat.SqlDbInitializer, Version=1.0.0.0, Culture=neutral, PublicKeyToken=11c252a207597415" />
        <add className="Nat.Web.ReportManager.ReportManagerInitializer, Nat.Web.ReportManager, Version=1.0.0.0, Culture=neutral, PublicKeyToken=11c252a207597415" />
      </initializerClasses>
      <datasources>
      </datasources>
    </Initializer>
  </Nat.Initializer>
  <Nat.WebReportManager>
    <ReportInitializer>
      <reportPlugins>
      </reportPlugins>
    </ReportInitializer>
  </Nat.WebReportManager>
```
![16.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/16.png)
21. Скопировать файлы EmptyPage.aspx, MainPage.aspx, IFrameSite.Master, AutoCompleteHandler.ashx, DataSourceViewHandler.ashx, LinqToJavaScriptHandler.ashx из репозитория [AspWebGenSample](https://github.com/NATKazakhstan/AspWebGenSample) файлы и включить в проект
![17.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/17.png)
22. Запустить PowerDesigner 16.5 и создать модель
![18.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/18.png)
23. Выбрать Physical Data Model и заполнить название
![19.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/19.png)
![20.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/20.png)
![21.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/21.png)
![22.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/22.png)
![23.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/23.png)
![24.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/24.png)
![25.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/25.png)
![26.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/26.png)
![27.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/27.png)
![28.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/28.png)
![29.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/29.png)
![30.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/30.png)
![31.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/31.png)
![32.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/32.png)
![33.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/33.png)
![34.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/34.png)
![35.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/35.png)
![36.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/36.png)
![37.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/37.png)
![38.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/38.png)
![39.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/39.png)
![40.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/40.png)
![41.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/41.png)
![42.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/42.png)
![43.png](https://github.com/NATKazakhstan/AspWebGenSample/raw/master/wiki/img/43.png)
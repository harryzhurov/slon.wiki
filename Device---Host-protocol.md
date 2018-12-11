# Device - Host protocol (draft)

## Общие сведения

Описан протокол передачи информации (преимущественно видеопотока) от прибора (тепловизор, видеокамера) к удалённому РС. Протокол описывает формат передачи информации от разных каналов прибора с возможностью их произвольного чередования. Для идентификации переключения канала в потоке данных служит специальный признак -   Channel Frame Tag (CFT). Формат слова `CFT` представлен ниже:

<table>
  <tr>
    <td>15</td>
    <td>14</td>
    <td>13</td>
    <td>12</td>
    <td>11</td>
    <td>10</td>
    <td>9</td>
    <td>8</td>
    <td>7</td>
    <td>6</td>
    <td>5</td>
    <td>4</td>
    <td>3</td>
    <td>2</td>
    <td>1</td>
    <td>0</td>
  </tr>
  <tr>
    <td>CFT</td>
    <td align=center colspan="15">Data</td>
  </tr>
  <tr>
    <td>1</td>
    <td align=center colspan="10">Reserved</td>
    <td align=center colspan="5">Channel Number</td>
  </tr>
</table>

Формат передачи данных в каждом канале индивидуальный и зависит от приложения. 

В настоящий момент времени актуален только видеоканал, протокол передачи данных которого описан ниже.

## Формат передачи данных по видеоканалу

### Обязательная (базовая) часть


Видеопоток передаётся кадрами, сопровождаемыми служебной информацией. Для определения границы кадра используется специальный признак - Video Sync Tag (VST):

<table>
  <tr>
    <td>15</td>
    <td>14</td>
    <td>13</td>
    <td>12</td>
    <td>11</td>
    <td>10</td>
    <td>9</td>
    <td>8</td>
    <td>7</td>
    <td>6</td>
    <td>5</td>
    <td>4</td>
    <td>3</td>
    <td>2</td>
    <td>1</td>
    <td>0</td>
  </tr>
  <tr>
    <td>CFT</td>
    <td>VST</td>
    <td>T/Data</td>
    <td align=center colspan="13">Data</td>
  </tr>
  <tr>
    <td align=center>0</td>
    <td align=center>1</td>
    <td align=center>0/1/x</td>
    <td align=center colspan="13">Meta Data Block Size (MDBS)</td>
  </tr>
</table>

Поле `T` (Type) обозначает тип синхропризнака: 

* 0: начало кадра;
* 1: начало строки.

Поле `MDBS` определяет размер служебного заголовка, описывающего дополнительные параметры кадра и/или строки. Этот заголовок опционален и может быть опущен - в этом случае значение `MDBS` равно `0`.

Формат Meta Data Block (`MDB`) индивидуален для каждого канала. Ниже приведены примеры `MDB` для кадрового и строчного синхропризнаков.

Кадровый `MDB` (`MDBS` = 12) вместе с `VST`:

<table>
  <tr>
    <td>15</td>
    <td>14</td>
    <td>13</td>
    <td>12</td>
    <td>11</td>
    <td>10</td>
    <td>9</td>
    <td>8</td>
    <td>7</td>
    <td>6</td>
    <td>5</td>
    <td>4</td>
    <td>3</td>
    <td>2</td>
    <td>1</td>
    <td>0</td>
  </tr>
  <tr>
    <td>CFT</td>
    <td>VST</td>
    <td>T/Data</td>
    <td align=center colspan="13">Data</td>
  </tr>
  <tr>
    <td align=center>0</td>
    <td align=center>1</td>
    <td align=center>0</td>
    <td align=center colspan="13">MDBS: 15+</td>
  </tr>
  <tr>
    <td align=center>0</td>
    <td align=center>0</td>
    <td align=center colspan="6">x</td>
    <td align=left colspan="8">Frame Number[0]</td>
  </tr>
  <tr>
    <td align=center>0</td>
    <td align=center>0</td>
    <td align=center colspan="6">x</td>
    <td align=left colspan="8">...</td>
  </tr>
  <tr>
    <td align=center>0</td>
    <td align=center>0</td>
    <td align=center colspan="6">x</td>
    <td align=left colspan="8">Frame Number[3]</td>
  </tr>
  <tr>
    <td align=center>0</td>
    <td align=center>0</td>
    <td align=center colspan="6">x</td>
    <td align=left colspan="8">Timestamp[0]</td>
  </tr>
  <tr>
    <td align=center>0</td>
    <td align=center>0</td>
    <td align=center colspan="6">x</td>
    <td align=left colspan="8">...</td>
  </tr>
  <tr>
    <td align=center>0</td>
    <td align=center>0</td>
    <td align=center colspan="6">x</td>
    <td align=left colspan="8">Timestamp[7]</td>
  </tr>
  <tr>
    <td align=center>0</td>
    <td align=center>0</td>
    <td align=center colspan="14">Frame Size X</td>
  </tr>
  <tr>
    <td align=center>0</td>
    <td align=center>0</td>
    <td align=center colspan="14">Frame Size Y</td>
  </tr>
  <tr>
    <td align=center>0</td>
    <td align=center>0</td>
    <td align=center colspan="14">Pixel Width</td>
  </tr>
  <tr>
    <td align=center>0</td>
    <td align=center>0</td>
    <td align=center colspan="14">Extension Data Block 0 begin [optional]</td>
  </tr>
  <tr>
    <td align=center>0</td>
    <td align=center>0</td>
    <td align=center colspan="14">...</td>
  </tr>
  <tr>
    <td align=center>0</td>
    <td align=center>0</td>
    <td align=center colspan="14">Extension Data Block 0 end</td>
  </tr>
  <tr>
    <td align=center colspan="16">...</td>
  </tr>
  <tr>
    <td align=center>0</td>
    <td align=center>0</td>
    <td align=center colspan="14">Extension Data Block N begin [optional]</td>
  </tr>
  <tr>
    <td align=center>0</td>
    <td align=center>0</td>
    <td align=center colspan="14">...</td>
  </tr>
  <tr>
    <td align=center>0</td>
    <td align=center>0</td>
    <td align=center colspan="14">Extension Data Block N end</td>
  </tr>
</table>

Строчный `MDB` (`MDBS` = 1) вместе с `VST`:

<table>
  <tr>
    <td>15</td>
    <td>14</td>
    <td>13</td>
    <td>12</td>
    <td>11</td>
    <td>10</td>
    <td>9</td>
    <td>8</td>
    <td>7</td>
    <td>6</td>
    <td>5</td>
    <td>4</td>
    <td>3</td>
    <td>2</td>
    <td>1</td>
    <td>0</td>
  </tr>
  <tr>
    <td>CFT</td>
    <td>VST</td>
    <td>T/Data</td>
    <td align=center colspan="13">Data</td>
  </tr>
  <tr>
    <td align=center>0</td>
    <td align=center>1</td>
    <td align=center>1</td>
    <td align=center colspan="13">MDBS: 1</td>
  </tr>
  <tr>
    <td align=center>0</td>
    <td align=center>0</td>
    <td align=center colspan="2">x</td>
    <td align=left colspan="12">Line Number</td>
  </tr>
</table>

### Блоки расширений

Для обеспечения требуемой гибкости, возникающей из-за разнообразия целевой конфигурации, протокол предусматривает блоки расширений в `MDB`. Блок расширения является опциональным и описывает параметры, специфичные для конкретного целевого прибора. В настоящий момент поддерживаются два блока расширений:

* параметры ПЗС приёмника телевизионной (ТВ) камеры;
* параметры активно-импульсного режима ТВ камеры.

#### Блок параметров ПЗС приёмника ТВ камеры

<table>
  <tr>
    <td>15</td>
    <td>14</td>
    <td>13</td>
    <td>12</td>
    <td>11</td>
    <td>10</td>
    <td>9</td>
    <td>8</td>
    <td>7</td>
    <td>6</td>
    <td>5</td>
    <td>4</td>
    <td>3</td>
    <td>2</td>
    <td>1</td>
    <td>0</td>
  </tr>
  <tr>
    <td>CFT</td>
    <td>VST</td>
    <td align=left colspan="14">Parameter Name</td>
  </tr>
  <tr>
    <td align=center>0</td>
    <td align=center>0</td>
    <td align=left colspan="14">Status Register (SR)</td>
  </tr>
  <tr>
    <td align=center>0</td>
    <td align=center>0</td>
    <td align=left colspan="14">Integer Exposition</td>
  </tr>
  <tr>
    <td align=center>0</td>
    <td align=center>0</td>
    <td align=left colspan="14">Fractional Exposition</td>
  </tr>
  <tr>
    <td align=center>0</td>
    <td align=center>0</td>
    <td align=left colspan="14">PGA</td>
  </tr>
</table>

#### Блок параметров активно-импульсного режима ТВ камеры

<table>
  <tr>
    <td>15</td>
    <td>14</td>
    <td>13</td>
    <td>12</td>
    <td>11</td>
    <td>10</td>
    <td>9</td>
    <td>8</td>
    <td>7</td>
    <td>6</td>
    <td>5</td>
    <td>4</td>
    <td>3</td>
    <td>2</td>
    <td>1</td>
    <td>0</td>
  </tr>
  <tr>
    <td>CFT</td>
    <td>VST</td>
    <td align=left colspan="14">Parameter Name</td>
  </tr>
  <tr>
    <td align=center>0</td>
    <td align=center>0</td>
    <td align=left colspan="14">Pulse Count</td>
  </tr>
  <tr>
    <td align=center>0</td>
    <td align=center>0</td>
    <td align=left colspan="14">Pulse Delay</td>
  </tr>
  <tr>
    <td align=center>0</td>
    <td align=center>0</td>
    <td align=left colspan="14">Response Intergation Time</td>
  </tr>
  <tr>
    <td align=center>0</td>
    <td align=center>0</td>
    <td align=left colspan="14">Pulse Trim</td>
  </tr>
  <tr>
    <td align=center>0</td>
    <td align=center>0</td>
    <td align=left colspan="14">Pulse Width</td>
  </tr>
</table>

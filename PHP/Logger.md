
---
теги: #php
тип: код
статус: актуально
создано: 28.01.2026
обновлено: 28.01.2026
релевантность: #высокая 
---

# Logger

## 📌 Контекст и назначение

Логгер есть логгер

Подключение $logger = new Logger(__DIR__ . '/log.log'); 
И не забыть дать права. 
## 💻 Код

### Базовый
```php
<?php  
  
class Logger  
{  
    private string $logFile;  
    private int $maxFileSize;  
    private bool $enabled;  
    private string $dateFormat;  
  
    /**  
     * Конструктор класса логгера     *     * @param string $path Путь к файлу логов  
     * @param int $maxSize Максимальный размер файла в байтах (по умолчанию 10 МБ)  
     * @param bool $enabled Включен ли логгер (по умолчанию true)  
     * @param string $dateFormat Формат даты для записей лога  
     */    public function __construct(  
        string $path,  
        int $maxSize = 10485760, // 10 МБ  
        bool $enabled = true,  
        string $dateFormat = 'Y-m-d H:i:s'  
    ) {  
        $this->logFile = $path;  
        $this->maxFileSize = $maxSize;  
        $this->enabled = $enabled;  
        $this->dateFormat = $dateFormat;  
  
        // Создаем директорию для логов, если она не существует  
        $dir = dirname($path);  
        if (!is_dir($dir)) {  
            mkdir($dir, 0777, true);  
        }  
    }  
  
    /**  
     * Запись данных в лог     *     * @param string $title Заголовок записи  
     * @param array $data Данные для логирования  
     * @param string $level Уровень логирования (info, error, warning, debug)  
     * @return bool Успешность операции  
     */    public function write(string $title, array $data = [], string $level = 'info'): bool  
    {  
        if (!$this->enabled) {  
            return false;  
        }  
  
        // Проверяем размер файла и выполняем ротацию при необходимости  
        $this->rotateIfNeeded();  
  
        // Формируем запись лога  
        $timestamp = date($this->dateFormat);  
        $dataString = $this->formatData($data);  
  
        $logEntry = sprintf(  
            "[%s] [%s] %s: %s\n",  
            $timestamp,  
            strtoupper($level),  
            $title,  
            $dataString  
        );  
  
        // Записываем в файл  
        return file_put_contents($this->logFile, $logEntry, FILE_APPEND | LOCK_EX) !== false;  
    }  
  
    /**  
     * Запись информационного сообщения     */    public function info(string $title, array $data = []): bool  
    {  
        return $this->write($title, $data, 'info');  
    }  
  
    /**  
     * Запись сообщения об ошибке     */    public function error(string $title, array $data = []): bool  
    {  
        return $this->write($title, $data, 'error');  
    }  
  
    /**  
     * Запись предупреждения     */    public function warning(string $title, array $data = []): bool  
    {  
        return $this->write($title, $data, 'warning');  
    }  
  
    /**  
     * Запись отладочной информации     */    public function debug(string $title, array $data = []): bool  
    {  
        return $this->write($title, $data, 'debug');  
    }  
  
    /**  
     * Включение/выключение логгера     */    public function setEnabled(bool $enabled): void  
    {  
        $this->enabled = $enabled;  
    }  
  
    /**  
     * Установка максимального размера файла     */    public function setMaxFileSize(int $bytes): void  
    {  
        $this->maxFileSize = $bytes;  
    }  
  
    /**  
     * Очистка файла логов     */    public function clear(): bool  
    {  
        if (file_exists($this->logFile)) {  
            return file_put_contents($this->logFile, '') !== false;  
        }  
        return true;  
    }  
  
    /**  
     * Получение текущего размера файла логов     */    public function getFileSize(): int  
    {  
        return file_exists($this->logFile) ? filesize($this->logFile) : 0;  
    }  
  
    /**  
     * Проверка и ротация файла при превышении размера     */    private function rotateIfNeeded(): void  
    {  
        if (!file_exists($this->logFile)) {  
            return;  
        }  
  
        $fileSize = filesize($this->logFile);  
  
        if ($fileSize >= $this->maxFileSize) {  
            // Создаем бэкап старого файла  
            $backupFile = $this->logFile . '.' . date('Y-m-d_H-i-s') . '.bak';  
  
            // Переименовываем текущий файл  
            rename($this->logFile, $backupFile);  
  
            // Очищаем основной файл  
            $this->clear();  
  
            // Опционально: можно удалить старые бэкапы  
            $this->cleanOldBackups(dirname($this->logFile));  
        }  
    }  
  
    /**  
     * Очистка старых бэкапов (оставляет только последние N файлов)     */    private function cleanOldBackups(string $directory, int $keepLast = 5): void  
    {  
        $pattern = $this->logFile . '.*.bak';  
        $backupFiles = glob($pattern);  
  
        if (count($backupFiles) > $keepLast) {  
            // Сортируем по времени изменения (сначала старые)  
            usort($backupFiles, function($a, $b) {  
                return filemtime($a) - filemtime($b);  
            });  
  
            // Удаляем старые файлы, оставляя только последние $keepLast  
            $filesToDelete = array_slice($backupFiles, 0, count($backupFiles) - $keepLast);  
  
            foreach ($filesToDelete as $file) {  
                unlink($file);  
            }  
        }  
    }  
  
    /**  
     * Форматирование данных для записи в лог     */    private function formatData(array $data): string  
    {  
        if (empty($data)) {  
            return 'No data';  
        }  
  
        try {  
            // Пытаемся преобразовать в JSON с читаемым форматированием  
            $json = json_encode($data, JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES);  
  
            if ($json === false) {  
                // Если JSON не удалось создать, используем print_r  
                return print_r($data, true);  
            }  
  
            return $json;  
        } catch (Exception $e) {  
            return 'Error formatting data: ' . $e->getMessage();  
        }  
    }  
  
    /**  
     * Получение содержимого лог-файла     */    public function getLogContent(int $lines = 100): string  
    {  
        if (!file_exists($this->logFile)) {  
            return '';  
        }  
  
        $content = file_get_contents($this->logFile);  
  
        if ($lines > 0) {  
            $allLines = explode("\n", $content);  
            $lastLines = array_slice($allLines, -$lines);  
            $content = implode("\n", $lastLines);  
        }  
  
        return $content;  
    }  
}
```

## 🔧 Оптимизации и лучшие практики

### Производительность
1. **Кэширование:** Переписать на хеширование размера файла

## 📝 Чеклист использования

### Перед началом работы

- [ ] Проверить права файла


---

## 🏷️ Теги

#самописныйКод

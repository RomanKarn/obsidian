
---
теги: #amo #api 
статус: актуально
создано: 28.01.2026
обновлено: 28.01.2026
релевантность: #высокая
---

# AmoAPI расширяемый

## 📌 Контекст и назначение
*Краткое описание: что это, зачем нужно, в каких сценариях используется*

## 🔧 Основные методы

### `request($method, $endpoint, $params = [])`

**Назначение:** Базовый метод для запросов к API.

**Параметры:**

- `$method` - HTTP-метод (GET/POST/PATCH)
    
- `$endpoint` - путь API (`/api/v4/leads`)
    
- `$params` - данные запроса (массив)
    

**Возвращает:** Массив с ответом API

**Пример:**


```
php

// GET запрос
$response = $api->request('GET', '/api/v4/leads', [
    'page' => 1,
    'limit' => 100
]);

// POST запрос
$api->request('POST', '/api/v4/leads', [
    'name' => 'Новая сделка'
]);
```



## ⚙️ Конфигурация

### Заголовки по умолчанию

- `Authorization: Bearer {token}`
    
- `Content-Type: application/json`
    

### Логирование

Автоматическое в `logAmoApi.log` при ошибках (HTTP >= 400).
## 💻 Пример кода

### Базовый
```php
<?php  

require_once("Logger.php");  
  
use Exception;  
use Logger;  
  
class AmoApi  
{  
    private string $domain;  
    private string $accessToken;  
    private array $defaultHeaders;  
    private Logger $logger;  
  
    public function __construct(string $subdomain, string $accessToken)  
    {  
        $this->domain = "https://{$subdomain}.amocrm.ru";  
        $this->accessToken = $accessToken;  
        $this->defaultHeaders = [  
            'Authorization: Bearer ' . $this->accessToken,  
            'Content-Type: application/json',  
        ];  
        $this->logger = new Logger(__DIR__ . '/logAmoApi.log');  
    }  
  
    private function request(string $method, string $endpoint, array $params = [], array $headers = []): array  
    {  
        $url = $this->domain . $endpoint;  
  
        // Для GET-запросов параметры добавляем в URL  
        if ($method === 'GET' && !empty($params)) {  
            $url .= '?' . http_build_query($params);  
        }  
  
        $ch = curl_init();  
        curl_setopt($ch, CURLOPT_URL, $url);  
        curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);  
        curl_setopt($ch, CURLOPT_HTTPHEADER, array_merge($this->defaultHeaders, $headers));  
        curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, false);  
        curl_setopt($ch, CURLOPT_SSL_VERIFYHOST, false);  
  
        if ($method === 'POST') {  
            curl_setopt($ch, CURLOPT_POST, true);  
            curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode($params, JSON_UNESCAPED_UNICODE));  
        } elseif ($method === 'PATCH') {  
            curl_setopt($ch, CURLOPT_CUSTOMREQUEST, 'PATCH');  
            curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode($params, JSON_UNESCAPED_UNICODE));  
        }  
  
        $response = curl_exec($ch);  
        $httpCode = curl_getinfo($ch, CURLINFO_HTTP_CODE);  
        $curlError = curl_error($ch);  
        curl_close($ch);  
  
        if ($curlError) {  
            throw new Exception('CURL Error: ' . $curlError);  
        }  
  
        $result = json_decode($response, true) ?: [];  
  
        if ($httpCode >= 400) {  
            $this->logger->error('API Error', [  
                'http_code' => $httpCode,  
                'response' => $result,  
                'url' => $url  
            ]);  
  
            throw new Exception(  
                'API Error: ' . ($result['detail'] ?? $result['title'] ?? 'Unknown error') .  
                ' (HTTP ' . $httpCode . ')'  
            );  
        }  
  
        return $result;  
    }  
}
```


### Получения всех данных 

```php
<?php
public function getLeads(array $filters = [], int $limit = 250, array $with = []): array  
{  
    $allLeads = [];  
    $page = 1;  
    $processed = 0;  
  
    do {  
        $params = [  
            'page' => $page,  
            'limit' => $limit,  
        ];  
  
        // Добавляем фильтры в правильном формате для amoCRM API v4  
        foreach ($filters as $key => $value) {  
            $params[$key] = $value;  
        }  
  
        // Добавляем with-параметры  
        if (!empty($with)) {  
            $params['with'] = implode(',', $with);  
        }  
  
        try {  
            $response = $this->request('GET', '/api/v4/leads', $params);  
  
            if (empty($response['_embedded']['leads'])) {  
                break;  
            }  
  
            $leads = $response['_embedded']['leads'];  
            $allLeads = array_merge($allLeads, $leads);  
            $processed += count($leads);  
  
            // Проверяем, есть ли следующая страница  
            if (count($leads) < $limit) {  
                break;  
            }  
  
            $page++;  
            usleep(250000); // Пауза 0.25 секунды между запросами  
  
        } catch (Exception $e) {  
            $this->logger->error("Error fetching leads page {$page}", [  
                'error' => $e->getMessage(),  
                'page' => $page,  
                'filters' => $filters  
            ]);  
            break;  
        }  
  
    } while (true);  
  
    return $allLeads;  
}

```

---

## 🏷️ Теги
#самописныйКод 

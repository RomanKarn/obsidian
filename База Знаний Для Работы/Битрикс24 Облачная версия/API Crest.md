
---
теги: []
тип: api_документация
статус: актуально
создано: 26.02.2026
обновлено: 26.02.2026
релевантность: #высокая 
---

# API Crest

## 📌 Контекст и назначение
Надстройка над обычным CRest, для уменьшения количества методов.

## 📚 Методы / Эндпоинты

call простой вызов

batch массовый запрос по api

![[CRest.php]]
![[settings.php]]
## 💻 Пример кода

### Основной класс
```php
<?php  
    
class BitrixRestClient  
{  
    public function __construct(private readonly Logger $logger)  
    {  
    }  
  
    /**  
     * Обычный REST вызов     *     * @throws \RuntimeException  
     */    public function call(string $method, array $params = []): array  
    {  
        try {  
            $result = CRest::call($method, $params);  
  
            $this->assertNoError($result, $method, $params);  
  
            return $result;  
        } catch (\Throwable $e) {  
            $this->logger->error("Bitrix call failed", [  
                'method' => $method,  
                'params' => $params,  
                'error' => $e->getMessage()  
            ]);  
            throw $e;  
        }  
    }  
  
    /**  
     * Batch вызов     *     * $commands формат:     * [     *   'key1' => [     *       'method' => 'crm.lead.get',     *       'params' => ['id' => 1]     *   ],     *   'key2' => [     *       'method' => 'crm.lead.get',     *       'params' => ['id' => 2]     *   ]     * ]     *     * @throws \RuntimeException  
     */    public function batch(array $commands, int $halt = 0): array  
    {  
        try {  
            if (empty($commands)) {  
                return [];  
            }  
  
            if (count($commands) > 50) {  
                throw new \InvalidArgumentException('Batch limit exceeded (max 50 commands)');  
            }  
  
            $result = CRest::callBatch($commands, $halt);  
  
            $this->assertNoError($result, 'batch', $commands);  
  
            return $result;  
        } catch (\Throwable $e) {  
            $this->logger->error("Bitrix batch failed", [  
                'commands' => $commands,  
                'error' => $e->getMessage()  
            ]);  
            throw $e;  
        }  
    }  
  
    /**  
     * Проверка на ошибки Bitrix API     */    private function assertNoError(array $result, string $method, array $params): void  
    {  
        if (isset($result['error'])) {  
            throw new \RuntimeException(  
                "Bitrix API error in {$method} [{$result['error']}]: {$result['error_description']}"  
            );  
        }  
    }  
}
```
---
### Пример вызова обычного call
```php
<?php

$result = [];  
$start = 0;  
$limit = 50;  
  
$ids = array_map('intval', array_unique($ids));  
  
do {  
    $response = $this->client->call('crm.item.list', [  
        'entityTypeId' => 1090,  
        'filter'       => [  
            'assignedById' => $ids,   // фильтр по ответственным  
        ],  
        'select'       => [           // укажите нужные поля 
            'id', 
        ],  
        'start'        => $start,  
    ]);  
  
    if (isset($response['error'])) {  
        error_log("crm.item.list error: " . print_r($response['error'], true));  
        break;  
    }  
  
    $items = $response['result']['items'] ?? [];  
    $result = array_merge($result, $items);  
  
    $total = $response['result']['total'] ?? 0;  
    $start += $limit;  
  
} while ($start < $total);  
  
return $result;
```
### Пример вызова batch
```php
<?php
$found = [];  
   
$first = $this->client->call('crm.item.list', [  
    'entityTypeId' => 1064,  
    'filter' => $filter,  
    'select' => ['id'],  
    'start' => 0  
]);  
  
$total = (int)$first['total'] ?? 0;  
  
$pageSize = 50;  
$starts = [];  
for ($i = 0; $i < max(1, $total); $i += $pageSize) {  
    $starts[] = $i;  
}  
  
$batchGroups = array_chunk($starts, 50);  
  
foreach ($batchGroups as $group) {  
  
    $commands = [];  
  
    foreach ($group as $i => $start) {  
        $commands["cmd{$i}"] = [  
            'method' => 'crm.item.list',  
            'params' => [  
                'entityTypeId' => 1064,  
                'filter' => $filter,  
                'select' => $select,  
                'start' => $start  
            ]  
        ];  
    }  
  
    $response = $this->client->batch($commands);  
  
    foreach ($response['result']['result'] ?? [] as $cmdResult) {  
        foreach ($cmdResult['items'] ?? [] as $row) {  
            $found[$row['id']] = $row;  
        }  
    }  
}  
  
return $found;

```


## 🏷️ Теги
#api #bitrix24Облако


*Заметка создана: 26.02.2026 12:39*
*Последнее обновление: 26.02.2026 12:39*
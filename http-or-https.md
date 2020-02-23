``
    public static function getUrl(int $id) : string
    {
        $scheme = (!empty($_SERVER['HTTPS']) && $_SERVER['HTTPS'] !== 'off') || $_SERVER['SERVER_PORT'] == 443
            ? 'http'
            : 'https';
        return "{$scheme}://{$_SERVER['SERVER_NAME']}/bitrix/admin/iblock_element_edit.php?IBLOCK_ID=3&type=offers&ID={$id}&lang=ru&WF=Y";
    }
``
```
<?php require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/header.php';

use \Bitrix\Highloadblock\HighloadBlockTable;
use \Bitrix\Highloadblock\HighloadBlockLangTable;

\Bitrix\Main\Loader::IncludeModule("highloadblock");

function createHighloadblock()
{
    $fields = [
        'NAME' => 'CheckoutData',
        'TABLE_NAME' => 'checkoutdata',
    ];
    $result = HighloadBlockTable::add($fields);
    if (!$result->isSuccess()) {
        return 'Error: '.implode('<br>', $result->getErrorMessages());
    }

    $hlId = $result->getId();

    HighloadBlockLangTable::add(['ID' => $hlId, 'LID' => 'ru', 'NAME' => 'Данные покупателей']);

    $oUserTypeEntity = new \CUserTypeEntity();
    $aUserFields = [
        [
            'ENTITY_ID'         => 'HLBLOCK_'.$hlId,
            'FIELD_NAME'        => 'UF_USER_NAME',
            'USER_TYPE_ID'      => 'string',
            'SORT'              => 10,
            'MULTIPLE'          => 'N',
            'MANDATORY'         => 'N',
            'SHOW_FILTER'       => 'Y',
            'SHOW_IN_LIST'      => 'Y',
            'EDIT_FORM_LABEL'   => [
                'ru'    => 'Имя и фамилия клиента',
                'en'    => 'User name',
            ],
            'LIST_COLUMN_LABEL' => [
                'ru'    => 'Имя и фамилия клиента',
                'en'    => 'User name',
            ],
            'LIST_FILTER_LABEL' => [
                'ru'    => 'Имя и фамилия клиента',
                'en'    => 'User name'],
        ],
        [
            'ENTITY_ID'         => 'HLBLOCK_'.$hlId,
            'FIELD_NAME'        => 'UF_PHONE',
            'USER_TYPE_ID'      => 'string',
            'SORT'              => 20,
            'MULTIPLE'          => 'N',
            'MANDATORY'         => 'N',
            'SHOW_FILTER'       => 'Y',
            'SHOW_IN_LIST'      => 'Y',
            'EDIT_FORM_LABEL'   => [
                'ru'    => 'Номер телефона',
                'en'    => 'User phone',
            ],
            'LIST_COLUMN_LABEL' => [
                'ru'    => 'Номер телефона',
                'en'    => 'User phone',
            ],
            'LIST_FILTER_LABEL' => [
                'ru'    => 'Номер телефона',
                'en'    => 'User phone'],
        ],
        [
            'ENTITY_ID'         => 'HLBLOCK_'.$hlId,
            'FIELD_NAME'        => 'UF_EMAIL',
            'USER_TYPE_ID'      => 'string',
            'SORT'              => 30,
            'MULTIPLE'          => 'N',
            'MANDATORY'         => 'N',
            'SHOW_FILTER'       => 'Y',
            'SHOW_IN_LIST'      => 'Y',
            'EDIT_FORM_LABEL'   => [
                'ru'    => 'Email адрес',
                'en'    => 'User email',
            ],
            'LIST_COLUMN_LABEL' => [
                'ru'    => 'Email адрес',
                'en'    => 'User email',
            ],
            'LIST_FILTER_LABEL' => [
                'ru'    => 'Email адрес',
                'en'    => 'User email'],
        ],
        [
            'ENTITY_ID'         => 'HLBLOCK_'.$hlId,
            'FIELD_NAME'        => 'UF_CITY',
            'USER_TYPE_ID'      => 'string',
            'SORT'              => 40,
            'MULTIPLE'          => 'N',
            'MANDATORY'         => 'N',
            'SHOW_FILTER'       => 'Y',
            'SHOW_IN_LIST'      => 'Y',
            'EDIT_FORM_LABEL'   => [
                'ru'    => 'Город',
                'en'    => 'User city',
            ],
            'LIST_COLUMN_LABEL' => [
                'ru'    => 'Город',
                'en'    => 'User city',
            ],
            'LIST_FILTER_LABEL' => [
                'ru'    => 'Город',
                'en'    => 'User city'],
        ],
        [
            'ENTITY_ID'         => 'HLBLOCK_'.$hlId,
            'FIELD_NAME'        => 'UF_USER_ID',
            'USER_TYPE_ID'      => 'string',
            'SORT'              => 50,
            'MULTIPLE'          => 'N',
            'MANDATORY'         => 'N',
            'SHOW_FILTER'       => 'N',
            'SHOW_IN_LIST'      => 'N',
            'EDIT_FORM_LABEL'   => [
                'ru'    => 'ID пользователя',
                'en'    => 'User ID',
            ],
            'LIST_COLUMN_LABEL' => [
                'ru'    => 'ID пользователя',
                'en'    => 'User ID',
            ],
            'LIST_FILTER_LABEL' => [
                'ru'    => 'ID пользователя',
                'en'    => 'User ID'],
        ],
    ];
    foreach($aUserFields as $userField) {
        $iUserFieldId = $oUserTypeEntity->Add($userField);
    }

    return 'Highloadblock has been created!';
}

echo createHighloadblock();
?>

<? require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/footer.php' ?>
```
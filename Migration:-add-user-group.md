```
require($_SERVER["DOCUMENT_ROOT"] . "/bitrix/modules/main/include/prolog_before.php");
$APPLICATION->SetTitle('Boo.ua');
global $USER;
if (!$USER->IsAdmin()) {
    die("Access denied! Please login as admin.");
}

use \Bitrix\Main\GroupTable;

\Bitrix\Main\Loader::IncludeModule("sale");

function migrate()
{
    $code = 'supplier';
    $propsGroupCount = GroupTable::getCount(['=STRING_ID' => $code]);
    if ($propsGroupCount <= 0) {
        $arGroup = [
            'ACTIVE' => 'Y',
            'STRING_ID' => $code,
            'NAME' => 'Поставщики',
            'DESCRIPTION' => 'Возможность видеть неактивные товары на сайте'
        ];

        $result = GroupTable::add($arGroup);
        if ($result->isSuccess()) {
            echo 'User group '.$code. 'has been created!';
        }
        else
            echo implode('<br />', $result->getErrorMessages());

    }
    else
        echo 'User group already exists!';

    return true;
}

migrate();
```
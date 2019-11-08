```
require($_SERVER["DOCUMENT_ROOT"] . "/bitrix/modules/main/include/prolog_before.php");
$APPLICATION->SetTitle('Boo.ua');
global $USER;
if (!$USER->IsAdmin()) {
    die("Access denied! Please login as admin.");
}

use \Bitrix\Sale\Internals\OrderPropsVariantTable;

\Bitrix\Main\Loader::IncludeModule("sale");

function migrate()
{
    $orderTypeId = 40;
    $value = 'onclick_checkout';
    $propsEnumCount = OrderPropsVariantTable::getCount(['=ORDER_PROPS_ID' => $orderTypeId, '=VALUE' => $value]);
    if ($propsEnumCount <= 0) {
        $arEnum = [
            'ORDER_PROPS_ID' => 40,
            'NAME' => $value,
            'VALUE' => $value,
            'SORT' => 100,
            'DESCRIPTION' => 'Быстрый заказ на странице оформления заказа'
        ];

        $result = OrderPropsVariantTable::add($arEnum);
        if ($result->isSuccess()) {
            echo 'Enum property '.$value. 'has been created!';
        }
        else
            echo implode('<br />', $result->getErrorMessages());

    }
    else
        echo 'Enum value already exists!';

    return true;
}

migrate();
```
``
use Bitrix\Main\Application;
$request = Application::getInstance()->getContext()->getRequest();;
$value = $request->get("q");
`` 
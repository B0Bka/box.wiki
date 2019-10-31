`        switch ($status){
            case 'N':
                $result = '0';
                break;
            case in_array($status, $this->sucessStatus):
                $result = '3';
                break;
            case in_array($status, $this->cancelStatus):
                $result = '4';
                break;
            default :
                $result = '10';
                break;
        }
`
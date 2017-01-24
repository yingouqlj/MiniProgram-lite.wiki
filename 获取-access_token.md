#获取 access_token

```php
<?php

use Yingou\MiniProgram\MiniProgram;
$program=new MiniProgram(new ProgramConfig());
$program->accessToken->getToken();

```

若需要在新增的接口中定义需要access_token
定义常量  const NEED_ACCESS_TOKEN = true; 即可

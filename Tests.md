## Controller tests
```
class UsersControllerTest extends ControllerTestCase
{
    /**
     * @test
     */
    public function shouldRenderIndex()
    {
        //given

        //when
        $this->get('/users');

        //then
        $this->assertRenders('Users/index');
    }

    /**
     * @test
     */
    public function shouldRedirectToIndexOnSuccessInCreate()
    {
        //when
        $this->post('/users', array('user' => array(
            'login' => 'login'
        )));

        //then
        $this->assertRedirectsTo(usersPath());
    }
}
```



### Assertions

## Array assertions

## Mocking


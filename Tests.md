## Controller tests

Ouzo comes with Ouzo\Tests\ControllerTestCase class designed to ease controller testing.
ControllerTestCase allows you to verify that:
* there's a route for a given url
* controllers methods work as expected
* views are rendered without errors

```
class UsersControllerTest extends ControllerTestCase
{
    /**
     * @test
     */
    public function shouldRenderIndex()
    {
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
* assertRedirectsTo
* assertRenders

* assertAssignsModel
* assertAssignsValue

* assertRendersContent
* assertRenderedContentContains

## Array assertions

## Mocking


# UI testing with Mock Server
* Create test in `app/androidTest`


## Step 1 :: Create Mock Server


### MockedServer.kt
```
import fi.iki.elonen.NanoHTTPD

class MockedServer : NanoHTTPD(PORT) {

    companion object {
        private const val PORT = 4444
    }

    private var response: String? = null

    override fun serve(session: IHTTPSession): Response {
        return Response(response)
    }

    fun setResponse(response: String) {
        this.response = response
    }
}
```

### ReadDummyServerResponse.kt
```
import android.content.Context
import android.content.res.AssetManager
import androidx.test.platform.app.InstrumentationRegistry
import java.util.Scanner


object ReadDummyServerResponse {

    fun readJsonFile(fileName: String): String {
        val context: Context = InstrumentationRegistry.getInstrumentation().getContext();
        val assetManager: AssetManager = context.getAssets()
        val jsonFixtureFile = assetManager.open("files/$fileName")
        val s = Scanner(jsonFixtureFile).useDelimiter("\\A")
        return if (s.hasNext()) s.next() else ""
    }
}
```

## Step 2 :: Create Mock Response from server
* Create file `loginresponse.json` in folder `androidTest/assets/files`

```
[
  {
    "id": 1,
    "name": "Name from mock server",
    "username": "Bret",
    "email": "Sincere@april.biz",
    "address": {
      "street": "Kulas Light",
      "suite": "Apt. 556",
      "city": "Gwenborough",
      "zipcode": "92998-3874",
      "geo": {
        "lat": "-37.3159",
        "lng": "81.1496"
      }
    },
    "phone": "1-770-736-8031 x56442",
    "website": "hildegard.org",
    "company": {
      "name": "Romaguera-Crona",
      "catchPhrase": "Multi-layered client-server neural-net",
      "bs": "harness real-time e-markets"
    }
  }
]
```

## Step 3 :: Create test case and run
```
import androidx.test.espresso.Espresso.onView
import androidx.test.espresso.action.ViewActions
import androidx.test.espresso.action.ViewActions.click
import androidx.test.espresso.action.ViewActions.typeText
import androidx.test.espresso.assertion.ViewAssertions.matches
import androidx.test.espresso.matcher.ViewMatchers.withId
import androidx.test.espresso.matcher.ViewMatchers.withText
import androidx.test.ext.junit.rules.ActivityScenarioRule
import androidx.test.ext.junit.runners.AndroidJUnit4
import org.junit.Rule
import org.junit.Test
import org.junit.runner.RunWith
import com.example.demowithtest.R
import com.example.demowithtest.utility.MockedServer
import com.example.demowithtest.utility.ReadDummyServerResponse

@RunWith(AndroidJUnit4::class)
public class LoginActivityEspressoAndMockServerTest {

    @get:Rule
    val activityRule = ActivityScenarioRule(LoginActivity::class.java)

    @Test
    fun shouldShowUserDetailsWhenLoginCompletesSuccessfully() {
        val mockedServer = MockedServer()
        mockedServer.start()
        mockedServer.setResponse(ReadDummyServerResponse.readJsonFile("loginresponse.json"))

        onView(withId(R.id.edtEmail)).perform(typeText("Sincere@april.biz"))
        onView(withId(R.id.edtPassword)).perform(typeText("CorrectPassword123456"))
        onView(withId(R.id.edtPassword)).perform(ViewActions.closeSoftKeyboard())
        onView(withId(R.id.btnLogin)).perform(click())

        onView(withId(R.id.txtWelcomeMsg)).check(matches(withText("Hello \nName from mock server")))

        mockedServer.stop()
    }

}
```
# viewModel


### viewModel이란?

viewModel은 필요한 데이터를 저장해서 관리하는 창고에요.
쌀농사를 예로 든다면, 농부가 쌀을 수확하고 (api 데이터 가져오기) 창고에 쌀을 저장하고 (viewModel에 데이터 저장),
배고프면 꺼내서 밥을 지어 먹는 (viewModel에서 꺼내서 뷰에 화면 그리기) 과정이에요.
하나 차이점은 viewModel은 곡물의 상태와 종류에 따라 다양한 종류의 밥 (잡곡밥, 보리밥 등등) 을 "자동으로" 지어준다는 것.
즉, 데이터가 변경될 때마다 자동으로 뷰를 업데이트해줍니다.
여기서 핵심 키워드는 2가지에요. 아래의 2가지가 정말 중요하고, 이것 때문에 안드로이드에서 viewModel을 이용한 MVVM 패턴을 많이 사용합니다.

1. 원하는 뷰를 자동으로 갱신한다는 것
2. MainActivity와 같은 화면에 들어가는 로직을 매우 최소화한다는 것

<br/><br/>

### viewModel을 선언하는 방법

```
@AndroidEntryPoint
class MainActivity: AppCompatActivity() {
    private lateinit var binding: ActivityMainBinding
    private val mainViewModel by viewModels<MainViewModel>()

   override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        binding = DataBindingUtil.setContentView(this, R.layout.activity_main)
        binding.viewModel = mainViewModel
        binding.lifecycleOwner = this
    }
}
```

위의 MainActivity에서 창고(viewModel)를 하나 만들어줬어요. 이제 창고에 어떤 곡물(데이터)을 저장하고 관리할지 정해야 돼요.
```
@HiltViewModel
class MainViewModel @Inject constructor(
    private val papagoUsecase: PapagoUsecase
) : ViewModel() {
    // "viewModel 내"에서 papago 번역 결과를 바꾸기 위한 변수 (_papagoTranslatedText.value = "변환된 값")
    private val _papagoTranslatedText = MutableLiveData<String>().apply {
        value = "Please enter the content to be translated."
    }
    // "viewModel 밖"에서 papago 번역 결과를 바꾸기 위한 변수 (viewModel.papagoTranslatedText.value = "변환된 값")
    val papagoTranslatedText: LiveData<String> = _papagoTranslatedText


    fun getTranslateResult(text: String) {
        viewModelScope.launch {
            _papagoTranslatedText.value = text
        }
    }
}
```

위에 보면 _papagoTranslatedText 와 papagoTranslatedText를 따로 만들어서 쓰는데, 이렇게 나눠서 쓰는 이유는 따로 설명하지 않겠습니다. 일종의 약속이라고 생각해주세요.
언더바( _ ) 가 붙은 _papagoTranslatedText 변수는 "viewModel 내"에서 papago 번역 결과를 바꾸기 위한 변수(_papagoTranslatedText.value = "변환된 값")이며,
언더바가 붙지 않은 papagoTranslatedText 변수는 viewModel이 아닌 다른 곳에서 쓰기 위한 변수에요.

getTranslatedResult 함수는 papagoTranslatedText 값을 변환시키는 함수에요. 저기서 viewModelScope는 Coroutine을 viewModel 내에서 쓰기 위한 방법이며, 코루틴을
써보셨다면 한 번 쯤은 보셨을만한
```
CoroutineScope(Dispatcher.IO).launch {
  ...
}
```

와 같은 기능을 합니다. 저 함수를 여기저기서 불러다 쓸거에요. 저 함수가 호출되는 순간 -> papagoTranslatedText의 값이 변경되게 되고, -> papagoTranslatedText와 연결되어 있는 텍스트뷰가 자동으로 업데이트됩니다.

<br/><br/>

### viewModel의 papagoTranslatedText를 바꿔보자

방법은 생각보다 간단합니다. 아래와 같이 만들 수 있습니다.
```

@AndroidEntryPoint
class MainActivity : AppCompatActivity() {
    private lateinit var binding: ActivityMainBinding
    private val mainViewModel by viewModels<MainViewModel>()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        binding = DataBindingUtil.setContentView(this, R.layout.activity_main)
        binding.viewModel = mainViewModel
        binding.lifecycleOwner = this
        
        initViewModel()
        initClickListener()
    }
    
    // viewModel의 데이터(livedata)들과 view를 연결해주는 함수입니다. 만들어서 onCreate에서 호출해주세요.
    private fun initViewModel() {
        binding.viewModel?.papagoTranslatedText?.observe(this) { translatedText ->
            binding.tvMainEnglish.text = translatedText
        }
    }

    // 뷰에 어떤 액션이 주어지면 필요한 viewModel의 함수를 호출해주는 리스너를 여기서 초기화 해주세요.
    private fun initClickListener() {
        binding.btnMainTranslate.setOnClickListener {
            mainViewModel.getTranslateResult(binding.tietMainKorean.text.toString())
        }
    }
}
```

initViewModel 함수에서 **observe**라는 개념이 나왔습니다. 컴퓨터공학의 소프트웨어 아키텍처 중에 **Observer Pattern (옵저버 패턴)** 이라는 것이 있습니다. 조금 어려운 개념인데 쉽게 말하면 

`어떤 객체를 바라보고 있다가, 그 객체에 대한 값이 변경될 때마다 (함수를 호출해서 값을 변경해준다거나 등등...) 그에 대한 적당한 액션을 취하라!`

라고 명령을 내리는 것이 옵저버 패턴, 혹은 관찰자 패턴이라고 부르는 것입니다. 위에서는 viewModel의 papagoTranslatedText라는 데이터가 변경될 때마다 tvMainEnglish라는 텍스트뷰를 papagoTranslatedText의 값으로 바꿔줘라! 라고 명령을 내려주는 것입니다.

그럼 데이터를 어느 시점에 바꿔주면 될까요? 그에 대한 정의를 아래의 함수인 initClickListener에 정의해 놓았습니다. 아마 안드로이드 개발을 해보셨다면 굉장히 익숙하실거에요. btnMainTranslate라는 버튼을 가져와서, 클릭을 할 때마다 viewModel에 있었던 getTranslatedResult를 호출해줘라! 라고 해주는 것입니다. 위에서 보셨듯이 getTranslatedResult는 viewModel의 papagoTranslatedText 값을 변경하는 것이었죠? 그럼 observe에 의해서 tvMainEnglish 텍스트뷰를 우리가 추가적인 로직을 더 추가할 필요없이 알아서 바꿔지게 됩니다.

<br/><br/>

# ViewBinding & DataBinding

### ViewBinding & DataBinding의 활용

!! 아래의 내용은 조금 어려울 수 있습니다. 위의 내용만 가지고도 충분히 viewModel을 활용할 수 있으니 아래 내용이 어렵다면 굳이 여기까지 안 하셔도 좋습니다. (근데 코드가 깔끔해지는 것은 비밀)

문득 이런 생각을 하실 수 있습니다. _"어차피 이렇게 되면 변경 로직을 추가해줘야 하는 것인데, 생각보다 그렇게 자동화스럽지 않은데? MainActivity에 들어가는 로직도 은근히 복잡하고..."_
그래서 ViewBinding과 DataBinding을 활용하게 됩니다. 
ViewBinding과 DataBinding은 xml파일에 로직을 넣어서 코드를 간결하게 만드는 방식이에요. 안드로이드의 xml파일에선 text=""나 onClick="" 으로 간단히 로직을 추가할 수 있는데, 이걸 잘 활용하면 kt 파일에서는 로직을 추가하지 않아도 된다는 점이 장점입니다.

위 둘을 잘 활용하게 되면 MainActivity에서 텍스트뷰와 버튼을 클릭하는 클릭리스너를 선언하지 않고도 값을 변경시키게 만들 수 있어요. 일단 presentation 안에 있는 build.gradle ( build.gradle (:presentation) )의 내용을 바꿔줘야 해요.
```
android {

    ...

    dataBinding {
        enabled true
    }

    ...

    buildFeatures {
        viewBinding true
    }
}
```
dataBinding과 viewBinding을 true로 해서 사용해주어야 합니다. 그리고 아래처럼 MainActivity와 xml파일을 작성해주세요. 설명을 주석으로 대체할게요.

activity_main.xml
```
// 아마 androidx.constraintlayout.widget.ConstraintLayout 가 최상위로 디폴트로 들어가있을텐데, 그걸 layout으로 바꿔서 묶어줘야해요. 
<?xml version="1.0" encoding="utf-8"?>
<layout xmlns:tools="http://schemas.android.com/tools"  
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto">

    // 그리고 data 태그 안의 varable에 viewModel을 설정해서 가져다 쓸 수 있게 만들어 주세요.
    <data>
        <variable
            name="viewModel"
            type="com.example.kuroutine.MainViewModel" />
    </data>

    <androidx.constraintlayout.widget.ConstraintLayout
        android:id="@+id/container"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:paddingTop="?attr/actionBarSize">

        <com.google.android.material.bottomnavigation.BottomNavigationView
            android:id="@+id/nav_view"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_marginStart="0dp"
            android:layout_marginEnd="0dp"
            android:background="?android:attr/windowBackground"
            app:layout_constraintBottom_toBottomOf="parent"
            app:layout_constraintLeft_toLeftOf="parent"
            app:layout_constraintRight_toRightOf="parent"
            app:menu="@menu/bottom_nav_menu" />

        <fragment
            android:id="@+id/nav_host_fragment_activity_main"
            android:name="androidx.navigation.fragment.NavHostFragment"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            app:defaultNavHost="true"
            app:layout_constraintBottom_toTopOf="@id/nav_view"
            app:layout_constraintLeft_toLeftOf="parent"
            app:layout_constraintRight_toRightOf="parent"
            app:layout_constraintTop_toTopOf="parent"
            app:navGraph="@navigation/mobile_navigation" />

        <Button
            android:id="@+id/btn_main_translate"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="84dp"
            // 여기서 클릭 메서드를 설정해줍니다. 규칙은 아래와 같이 @{람다식} 으로 만들어주세요. 아래의 tietMainKorean은 id값을 MainActivity에서 쓰는 것처럼 해주시면 됩니다.
            android:onClick="@{() -> viewModel.getTranslateResult(tietMainKorean.getText().toString())}"
            android:text="번역!!"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintHorizontal_bias="0.498"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toBottomOf="@+id/til_main_korean" />

        <com.google.android.material.textfield.TextInputLayout
            android:id="@+id/til_main_korean"
            android:layout_width="324dp"
            android:layout_height="148dp"
            app:layout_constraintBottom_toTopOf="@+id/btn_main_translate"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintHorizontal_bias="0.505"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toTopOf="@+id/nav_host_fragment_activity_main">

            <com.google.android.material.textfield.TextInputEditText
                android:id="@+id/tiet_main_korean"
                android:layout_width="match_parent"
                android:layout_height="match_parent"
                android:hint="번역할 내용을 입력해주세요" />
        </com.google.android.material.textfield.TextInputLayout>

        <TextView
            android:id="@+id/tv_main_english"
            android:layout_width="319dp"
            android:layout_height="150dp"
            android:layout_marginBottom="20dp"
            // 텍스트 세팅도 onClick과 똑같아요. viewModel 안에 있던 papagoTranslatedText를 연결해주면 됩니다.
            android:text="@{viewModel.papagoTranslatedText}"
            app:layout_constraintBottom_toTopOf="@+id/nav_view"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toBottomOf="@+id/btn_main_translate" />

    </androidx.constraintlayout.widget.ConstraintLayout>


</layout>
```

MainActivity.kt
```
package com.example.kuroutine

import android.os.Bundle
import androidx.activity.viewModels
import com.google.android.material.bottomnavigation.BottomNavigationView
import androidx.appcompat.app.AppCompatActivity
import androidx.databinding.DataBindingUtil
import androidx.navigation.findNavController
import androidx.navigation.ui.AppBarConfiguration
import androidx.navigation.ui.setupActionBarWithNavController
import androidx.navigation.ui.setupWithNavController
import com.example.kuroutine.R
import com.example.kuroutine.databinding.ActivityMainBinding
import dagger.hilt.android.AndroidEntryPoint

@AndroidEntryPoint
class MainActivity : AppCompatActivity() {
    private lateinit var binding: ActivityMainBinding
    private val mainViewModel by viewModels<MainViewModel>()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        binding = DataBindingUtil.setContentView(this, R.layout.activity_main)
        binding.viewModel = mainViewModel // <- 이게 필요해요!! 이걸 선언해야 불러다 쓸 수 있게 됩니다. 없으면 아마 빌드 에러가 발생할거에요!
        binding.lifecycleOwner = this
    }
}
```

위에만 보면 참 쉬워보이는데, xml 파일에 작성한 저 람다식 적기가 은근 어렵습니다. 파라미터를 어떻게 넘기는지, 어떻게 가져오는지, 작성은 어떻게 하는건지 케이스가 조금 많을거에요. if문 같은 것도 못 걸어서 삼항 연산자를 써야하는 상황이 올 수도 있구요. 그래서 작성이 잘 안된다면 그냥 MainActivity에서 연결 선언해주는 것이 맘 편하긴 합니다. 대신 위의 MainActivity 파일을 보면, 연결하는 로직이 전혀 없죠? 굉장히 깔끔하게 만들 수 있습니다. (대신 xml 파일이 더러워집니다. 각각 장단점이 있긴 하죠.) 

<br/><br/>

# 마치며...

MVVM 패턴은 정말 쉽게 말해서 뷰와 데이터의 연결점을 극한으로 최소로 만드는 것이에요. 실제로 위의 설명만 보면 viewModel의 liveData (papagoTranslatedText) 는 대체 데이터가 어떻게 만들어져서 String으로 내려오는지, API가 업데이트됨에 따라 데이터를 불러오는 로직이 어떻게 변경이 되는지 전혀 알 수가 없고, 알 필요도 없게 돼요. 그냥 papagoTranslatedText는 스트링 타입이고, 이걸 뷰에다 갖다 꽂고만 있구나.. 정도만 알 수 있죠. 이렇게 하면 제가 API로 여러 작업을 한다고해도, 다른 분들은 제 작업을 알 필요가 없게 돼요. 제가 그냥 "youtube 데이터 불러오기 개발했어요! youtubeUsecase 라는 파일에 함수 정의했으니까 리턴 타입에 맞춰서 데이터 가져가주세요~" 라고만 말하면 뷰를 만드는 개발자 분들은 데이터 형태 보고 개발을 진행해주시면 됩니다. (대신 사전에 협의가 필요하긴 합니다. 어느 정도 기획적으로는 맞추긴 해야되니깐요.) 

viewModel과 MVVM 패턴은 실제로 현업에서 많이 사용하는 방식이고, 생각보다 굉장히 최신 기술이에요. 아마 굉장히 낯설 수 있습니다. 개발에 뜻이 있는 분들이라면 이제는 알아야할 필요가 커졌고, 그렇지 않은 분들도 한 번 쯤은 보셔도 좋을 만한 내용입니다. 어디선간 써먹지 않을까요? (가령 기획서 같은거 기안하고 팀장님한테까지 결재 올릴 때의 흐름이 이것과 비슷하죠 ㅋㅋㅋ 그러다가 빠꾸도 먹고..)

너무 많은 시간 쏟지 마시고 개발자 이야기 책 몇 페이지 읽는다고 생각하고 쭉 봐주세요. 모르는 것 있으시면 바로바로 물어보시면 됩니다~
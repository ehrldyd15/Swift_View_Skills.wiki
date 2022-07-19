# Alert Window 이슈

IOS 13버전 부터 Appdelegate에서 alert를 호출했을때 

alert가 윈도우 아래에 가려지는 이슈가 발생헀다.

여러가지 방법을 써봤지만 소용없었다.

문제는 윈도우 레벨 설정에 있었다. 

우선

AppDelegate에 

    let alertWindow: UIWindow = {
        let window = UIWindow(frame: UIScreen.main.bounds)
        window.windowLevel = UIWindow.Level.alert + 1 ✅
        
        return window
    }()

위와 같은 alertWindow 객체를 선언해주고

따로 빼둔 alert 익스텐션에서 구현해준다.

    struct BasicAlert {
        static func oneButtonAlert(title: String, message: String, completion: @escaping() -> Void) {
            let alert = UIAlertController(title: title, message: message, preferredStyle: UIAlertController.Style.alert)
            
            let okAction = UIAlertAction(title: "Alert_Button_Confirm".localized, style: .default) { (action) in
                completion()
            }
            
            alert.addAction(okAction)
            
            alert.show() ✅
        }
    }

    public extension UIAlertController {
        func show() {
            let appDelegate = UIApplication.shared.delegate as! AppDelegate
            let vc = UIViewController()
            
            vc.view.backgroundColor = .clear
            appDelegate.alertWindow.rootViewController = vc ✅
            appDelegate.alertWindow.makeKeyAndVisible() ✅
            
            vc.present(self, animated: true, completion: nil)
        }
    }

사용방법은 

    BasicAlert.oneButtonAlert(title: "Alert_Title".localized, message: "MDM_App_Install".localized, completion: {
        self.isMDMInstallAlert = false
        
        if let url = URL(string: MDMSetting.shared.serverConfig.installUrl) {
            UIApplication.shared.open(url, options: [:])
        }
    })

위와 같이 사용하면 되곘다.

### 참고자료

https://stackoverflow.com/questions/58131996/every-uialertcontroller-disappear-automatically-before-user-responds-since-ios/58133993#58133993
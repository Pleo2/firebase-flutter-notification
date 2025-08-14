# firebase-flutter-notification
description

shell
$    flutter pub add firebase_core firebase_messaging flutter_local_notifications
https://firebase.google.com/docs/flutter/setup?platform=android
configurar el cli de firebase y logear para crear proyecto de firebase

despues de seguir el tutorial
flutterfire configure

descargar el archivo (Android: Google Services JSON) que se encuentra en la configuracion del proyecto para agregar a android/app/. en la raiz de app

import 'package:firebase_core/firebase_core.dart';
    import 'firebase_options.dart';
    // ... other imports

    void main() async {
      WidgetsFlutterBinding.ensureInitialized();
      await Firebase.initializeApp(
        options: DefaultFirebaseOptions.currentPlatform,
      );
      runApp(MyApp());
}

Implementar Local Notifications Service:

import 'package:firebase_core/firebase_core.dart';
import 'package:flutter_local_notifications/flutter_local_notifications.dart';
import 'package:firebase_messaging/firebase_messaging.dart';

    class NotificationService {
      final FlutterLocalNotificationsPlugin flutterLocalNotificationsPlugin =
          FlutterLocalNotificationsPlugin();

      final FirebaseMessaging _firebaseMessaging = FirebaseMessaging.instance;

      Future<void> initializeLocalNotifications() async {
        const AndroidInitializationSettings initializationSettingsAndroid =
            AndroidInitializationSettings('@mipmap/ic_launcher'); // Use your app icon

        const DarwinInitializationSettings initializationSettingsDarwin =
            DarwinInitializationSettings(
          requestAlertPermission: true,
          requestBadgePermission: true,
          requestSoundPermission: true,
        );

        const InitializationSettings initializationSettings = InitializationSettings(
          android: initializationSettingsAndroid,
          iOS: initializationSettingsDarwin,
          macOS: initializationSettingsDarwin,
        );

        await flutterLocalNotificationsPlugin.initialize(
          initializationSettings,
          onDidReceiveNotificationResponse: (NotificationResponse notificationResponse) async {
            // Handle notification tap
            // You can navigate to a specific screen here based on payload
          },
        );
      }

      Future<void> showLocalNotification({
        required int id,
        required String title,
        required String body,
        String? payload,
      }) async {
        const AndroidNotificationDetails androidPlatformChannelSpecifics =
            AndroidNotificationDetails(
          'high_importance_channel', // Channel ID
          'High Importance Notifications', // Channel name
          channelDescription: 'This channel is used for important notifications.',
          importance: Importance.max,
          priority: Priority.high,
          showWhen: false,
        );
        const DarwinNotificationDetails darwinPlatformChannelSpecifics =
            DarwinNotificationDetails();

        const NotificationDetails platformChannelSpecifics = NotificationDetails(
          android: androidPlatformChannelSpecifics,
          iOS: darwinPlatformChannelSpecifics,
          macOS: darwinPlatformChannelSpecifics,
        );

        await flutterLocalNotificationsPlugin.show(
          id,
          title,
          body,
          platformChannelSpecifics,
          payload: payload,
        );
      }


      Future<void> initializePushNotifications() async {
        // Request permission for iOS and Web
        NotificationSettings settings = await _firebaseMessaging.requestPermission(
          alert: true,
          announcement: false,
          badge: true,
          carPlay: false,
          criticalAlert: false,
          provisional: false,
          sound: true,
        );

        print('User granted permission: ${settings.authorizationStatus}');

        // Get the device token
        String? token = await _firebaseMessaging.getToken();
        print('FCM Token: $token');
        // You might want to send this token to your backend server

        // Handle foreground messages
        FirebaseMessaging.onMessage.listen((RemoteMessage message) {
          print('Got a message whilst in the foreground!');
          print('Message data: ${message.data}');

          if (message.notification != null) {
            print('Message also contained a notification: ${message.notification}');
            // Display the push notification as a local notification
            showLocalNotification(
              id: 0, // You might want a unique ID
              title: message.notification!.title ?? 'New Notification',
              body: message.notification!.body ?? '',
              payload: message.data['payload'], // Pass data as payload
            );
          }
        });

        // Handle background messages
        FirebaseMessaging.onBackgroundMessage(_firebaseBackgroundHandler);

        // Handle messages when the app is opened from a terminated state
        FirebaseMessaging.onMessageOpenedApp.listen((RemoteMessage message) {
          print('Message opened app: ${message.notification}');
          // Navigate to a specific screen based on message data
          // Example: Navigator.pushNamed(context, '/message', arguments: message);
        });

        // Handle messages when the app is opened from a background state (iOS only)
        _firebaseMessaging.getInitialMessage().then((RemoteMessage? message) {
          if (message != null) {
             print('App opened from background (iOS): ${message.notification}');
             // Navigate to a specific screen based on message data
          }
        });
      }

       // Background message handler (must be top-level function) 
       // for the @pragma annotation allow a the compiler take the funcion like top level function
      @pragma('vm:entry-point')
      static Future<void> _firebaseBackgroundHandler(RemoteMessage message) async {
        await Firebase.initializeApp(); // Ensure Firebase is initialized in background
        print("Handling a background message: ${message.messageId}");
        // You can perform background tasks here, like showing a local notification
        // Note: This requires the flutter_local_notifications plugin to be initialized in the background isolate
      }

    }

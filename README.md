import 'package:flutter/material.dart';
import 'package:url_launcher/url_launcher.dart';
void main(){
  runApp(const MyApp()); 
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp( 
      home: HomePage(),
      debugShowCheckedModeBanner: false,
      theme: ThemeData.dark(), 
    );
  }
}

class HomePage extends StatefulWidget {
  const HomePage({super.key});

  @override
  State<HomePage> createState() => _HomePageState();
}

class _HomePageState extends State<HomePage> {
  void launchurl()async{
   final Uri songurl = Uri.parse('https://youtu.be/kiYxhtWpjtI');
  await launchUrl(songurl);
  } 

  @override
  Widget build(BuildContext context) {
    return Scaffold( 
      backgroundColor: Colors.blueGrey[900],
      body: SingleChildScrollView(
        child: Padding(
          padding: const EdgeInsets.only(top: 32.0, left: 24.0, right: 24.0, bottom: 24.0),
          child: Column( 
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              const SizedBox(height: 2,),
              Center(
                child: Column(
                  children: [
                    CircleAvatar(
                      radius: 80,
                      foregroundColor: Colors.blue.shade300,
                      backgroundImage: NetworkImage(
                          'https://picsum.photos/id/237/200/200'),
                    ),
                    const SizedBox(height: 30,),
                    const Text('John Doe',
                      style: TextStyle(
                        fontWeight: FontWeight.bold,
                        fontSize: 32,
                      ),
                    ),
                    const SizedBox(height: 33,),
                    const Text('Lorem Ipsum Dolor Sit Amet',
                      style: TextStyle(
                        fontSize: 16,
                        height: 1.5,
                        fontWeight: FontWeight.bold,
                      ),
                    )
                  ],
                ),
              ),

              Row(
                mainAxisAlignment: MainAxisAlignment.center,
                children: [
                  IconButton(onPressed: (){},
                      icon: Icon(Icons.web),
                      color: Colors.blue.shade300,
                    iconSize: 50,
                  ),
                  IconButton(onPressed: (){},
                    icon: Icon(Icons.mail),
                    color: Colors.blue.shade300,
                    iconSize: 50,
                  ),
                  IconButton(onPressed: (){},
                    icon: Icon(Icons.phone),
                    color: Colors.blue.shade300,
                    iconSize: 50,
                  ),
                ],
              ),

              Text('About Me',
                style: TextStyle(
                  fontWeight: FontWeight.bold,
                  fontSize: 40,
                ),
              ),
              const SizedBox(height: 12,),
              const Text(
                'Lorem ipsum dolor sit amet, consectetur adipiscing elit. Cras sagittis lobortis nisi, dignissim mattis ante molestie a. Ut elit enim, mollis quis massa eget, facilisis eleifend diam.',
                style: TextStyle(
                  fontSize: 16,
                  height: 1.5,
                  color: Colors.white70,
                ),
              ),
              const SizedBox(height: 40),

              const Text('My skills',
              style:TextStyle(
                fontSize: 25,
                fontWeight: FontWeight.bold,
                color: Colors.white,
              ),
              ),
              const SizedBox(height: 16),
              Wrap(
                runSpacing: 8,
                spacing: 8,
                children: [
                Chip(label: Text('Flutter', style: TextStyle(color: Colors.white),),
                    backgroundColor: Colors.lightBlue,
                  ),
                  Chip(label: Text('html', style: TextStyle(color: Colors.white),),
                    backgroundColor: Colors.lightBlue,
                  ),
                  Chip(label: Text('css', style: TextStyle(color: Colors.white),),
                    backgroundColor: Colors.lightBlue,
                  ),
                  Chip(label: Text('java', style: TextStyle(color: Colors.white),),
                    backgroundColor: Colors.lightBlue,
                  ),

                ],
              ),
                const SizedBox(height: 20),
                const Divider(color:Colors.green),
                const SizedBox(height: 20),
                const Text(
                  'my fav box',
                  style:  TextStyle(
                    fontSize: 20,
                    fontWeight: FontWeight.bold,
                    color:Colors.amber,

                  )
                ),
                const SizedBox(height: 20),
                Songbox(launchUrlCallback: launchurl)
            ],
          ),
        ),
      )
    );
  }
}
Widget Songbox({required VoidCallback launchUrlCallback}){ 
  return InkWell( 
    onTap: launchUrlCallback, 
    child: Container(
      padding: EdgeInsets.only(left: 10 , right: 10 , top: 10 , bottom: 10),
      decoration: BoxDecoration( 
        color: Colors.white10,
        borderRadius: BorderRadius.circular(10),
      ),
      child: Column(
        children: [
          ListTile( 
            leading: Icon(Icons.music_note_outlined, color: Colors.teal,),
            title:  Text('Kavita',
              style: TextStyle(
                fontWeight: FontWeight.bold,
              ),
            ),
            subtitle: Text('Arjan Dhillon',),
            trailing: IconButton( 
              icon: Icon(Icons.play_circle_fill, color: Colors.teal, size: 30),
              onPressed: launchUrlCallback, 
            ),
          ),
        ],
      ),
    ),
  );
}

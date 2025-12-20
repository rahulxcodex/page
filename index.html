import React, { useState, useEffect, useRef, useMemo } from 'react';
import { Heart, Star, Sun, Shield, Mail, ChevronRight, ChevronLeft, X, Sparkles, Smile, ArrowRight, Flower, Snowflake, Coffee, CloudRain, Zap, Calendar, CheckCircle, Music } from 'lucide-react';
import { initializeApp } from 'firebase/app';
import { getAuth, signInAnonymously, onAuthStateChanged, signInWithCustomToken } from 'firebase/auth';
import { getFirestore, collection, addDoc, serverTimestamp } from 'firebase/firestore';

// --- FIREBASE SETUP ---
const firebaseConfig = JSON.parse(__firebase_config);
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';

// --- CUSTOMIZATION AREA ---
const MY_CUSTOM_MESSAGE = `
Hii Praaachi,

Hope you are doing Okayy, and everything you are going through and everything you are fighting. Just a reminder that you are not alone

You have been everytime I felt low so a token of appriciation and o tell you I too am here. Sorry got a bit late, because was busy a lot lately, exams from monday.

Lots of Love,
Rahul
`;

// --- CUSTOM SCENE COMPONENTS ---

// 1. Snowman Dance Scene
const SnowmanScene = () => (
    <div className="relative w-64 h-64 flex items-end justify-center gap-4 filter drop-shadow-xl">
        <div className="relative animate-dance origin-bottom" style={{ animationDelay: '0s' }}>
            <div className="w-16 h-16 bg-white rounded-full absolute bottom-0 left-1/2 -translate-x-1/2 border-2 border-blue-100 shadow-inner"></div> 
            <div className="w-12 h-12 bg-white rounded-full absolute bottom-12 left-1/2 -translate-x-1/2 border-2 border-blue-100 flex items-center justify-center shadow-inner"> 
                <div className="flex gap-2">
                     <div className="w-1.5 h-1.5 bg-black rounded-full"></div> 
                     <div className="w-1.5 h-1.5 bg-black rounded-full"></div> 
                </div>
                <div className="w-2 h-2 bg-orange-500 rounded-full absolute top-1/2 left-1/2 transform -translate-y-1/2 translate-x-1"></div> 
                 <div className="w-16 h-2 bg-red-500 absolute -bottom-1 rounded-full"></div> 
            </div>
             <div className="w-12 h-8 bg-slate-700 absolute -top-8 left-1/2 -translate-x-1/2 rounded-t-lg"></div> 
             <div className="w-16 h-1 bg-slate-700 absolute -top-1 left-1/2 -translate-x-1/2 rounded-full"></div> 
        </div>
        <div className="relative animate-dance origin-bottom" style={{ animationDelay: '1s' }}>
            <div className="w-14 h-14 bg-white rounded-full absolute bottom-0 left-1/2 -translate-x-1/2 border-2 border-blue-100 shadow-inner"></div>
            <div className="w-10 h-10 bg-white rounded-full absolute bottom-10 left-1/2 -translate-x-1/2 border-2 border-blue-100 flex items-center justify-center shadow-inner">
                 <div className="flex gap-1.5">
                     <div className="w-1 h-1 bg-black rounded-full"></div>
                     <div className="w-1 h-1 bg-black rounded-full"></div>
                </div>
                <div className="w-1.5 h-1.5 bg-orange-500 rounded-full absolute top-1/2 left-1/2 transform -translate-y-1/2 -translate-x-2"></div>
                <div className="w-12 h-2 bg-green-500 absolute -bottom-1 rounded-full"></div>
            </div>
            <div className="w-4 h-4 bg-pink-400 absolute -top-4 left-1/2 -translate-x-1/2 rounded-full"></div> 
        </div>
    </div>
);

// 2. Flower Coffee Scene
const FlowerCoffeeScene = () => (
    <div className="relative w-72 h-64 flex items-end justify-center gap-8 filter drop-shadow-xl">
        <div className="flex flex-col items-center animate-clink origin-bottom-right">
            <div className="relative">
                 <Flower className="w-20 h-20 text-pink-400 fill-pink-200 animate-spin-slow" />
                 <div className="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-8 h-8 bg-yellow-300 rounded-full border-2 border-yellow-400 flex items-center justify-center">
                     <Smile className="w-5 h-5 text-yellow-700" />
                 </div>
            </div>
            <div className="h-12 w-1.5 bg-green-500"></div>
            <div className="relative -mt-8 -ml-8">
                 <div className="w-8 h-6 bg-white border border-gray-200 rounded-b-xl rounded-tr-xl relative overflow-visible">
                    <div className="absolute -top-4 left-1 animate-steam text-gray-400 text-xs">~</div>
                    <div className="absolute -top-3 left-4 animate-steam text-gray-400 text-xs" style={{animationDelay: '0.5s'}}>~</div>
                 </div>
            </div>
        </div>
        <div className="flex flex-col items-center animate-clink-mirror origin-bottom-left">
             <div className="relative">
                 <Flower className="w-20 h-20 text-purple-400 fill-purple-200 animate-spin-slow" style={{animationDirection: 'reverse'}} />
                 <div className="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-8 h-8 bg-yellow-300 rounded-full border-2 border-yellow-400 flex items-center justify-center">
                     <Smile className="w-5 h-5 text-yellow-700" />
                 </div>
            </div>
            <div className="h-12 w-1.5 bg-green-500"></div>
             <div className="relative -mt-8 -mr-8 transform scale-x-[-1]">
                 <div className="w-8 h-6 bg-white border border-gray-200 rounded-b-xl rounded-tr-xl relative overflow-visible">
                    <div className="absolute -top-4 left-1 animate-steam text-gray-400 text-xs">~</div>
                    <div className="absolute -top-3 left-4 animate-steam text-gray-400 text-xs" style={{animationDelay: '0.5s'}}>~</div>
                 </div>
            </div>
        </div>
         <div className="absolute bottom-0 w-48 h-2 bg-amber-800 rounded-full"></div>
         <div className="absolute bottom-2 w-32 h-16 bg-amber-100 rounded-t-full -z-10 opacity-50"></div>
    </div>
);

// 3. Needs Checker
const NeedsCheck = ({ onSave }) => {
    const [selected, setSelected] = useState(null);
    const options = [
        { id: 'hug', label: 'A Big Hug', icon: '🤗' },
        { id: 'laugh', label: 'A Good Laugh', icon: '😂' },
        { id: 'coffee', label: 'Coffee', icon: '☕' },
        { id: 'listen', label: 'Someone to Listen', icon: '👂' },
    ];

    const handleSelect = (opt) => {
        setSelected(opt.id);
        onSave('Need', opt.label);
    };

    return (
        <div className="w-full max-w-md pointer-events-auto relative z-20">
            <h3 className="text-xl text-white/90 mb-6 font-semibold">What do you need right now?</h3>
            <div className="flex flex-col gap-3">
                {options.map((opt) => (
                    <button
                        key={opt.id}
                        onClick={() => handleSelect(opt)}
                        className={`flex items-center gap-4 p-4 rounded-xl transition-all border-2 cursor-pointer ${selected === opt.id ? 'bg-white text-purple-600 border-white scale-105 shadow-xl' : 'bg-white/10 text-white border-white/30 hover:bg-white/20'}`}
                    >
                        <span className="text-2xl">{opt.icon}</span>
                        <span className="font-bold text-lg">{opt.label}</span>
                        {selected === opt.id && <CheckCircle className="ml-auto w-6 h-6 text-green-500 animate-bounce" />}
                    </button>
                ))}
            </div>
            {selected && (
                <div className="mt-6 text-white text-lg animate-fade-in font-medium bg-black/20 p-4 rounded-xl">
                    Consider it done. I'm on it! 🚀
                </div>
            )}
        </div>
    );
};

// 4. Interactive Mood Checker (Fixed Layout)
const MoodCheck = ({ onSave }) => {
    const [mood, setMood] = useState(null);

    const moods = [
        { id: 'happy', label: 'Happy', icon: <Smile className="w-8 h-8 text-yellow-500" />, msg: "Your Smile is Pretty Praaaaachi! Keep shining! ✨" },
        { id: 'tired', label: 'Tired', icon: <Zap className="w-8 h-8 text-blue-400" />, msg: "Sending you a giant virtual hug and lots of Happy energy! . 💤" },
        { id: 'sad', label: 'Sad', icon: <CloudRain className="w-8 h-8 text-indigo-400" />, msg: "I'm here. I'm always here. Whenever you need someone. ❤️" },
        { id: 'stressed', label: 'Stressed', icon: <Coffee className="w-8 h-8 text-orange-400" />, msg: "Deep breath. You got this. And if not, I've got you, Praaachi ☕" }
    ];

    const handleMoodSelect = (m) => {
        setMood(m);
        onSave('Mood', m.label);
    };

    return (
        <div className="flex flex-col items-center gap-6 w-full max-w-md mx-auto pointer-events-auto relative z-20">
            {!mood ? (
                <div className="grid grid-cols-2 gap-4 w-full">
                    {moods.map((m) => (
                        <button
                            key={m.id}
                            onClick={() => handleMoodSelect(m)}
                            className="flex flex-col items-center justify-center p-6 bg-white/20 backdrop-blur-md rounded-2xl hover:bg-white/30 hover:scale-105 transition-all shadow-lg border-2 border-white/20 cursor-pointer active:scale-95 group"
                        >
                            <div className="mb-2 p-2 bg-white rounded-full shadow-sm group-hover:rotate-12 transition-transform">{m.icon}</div>
                            <span className="font-bold text-white text-lg">{m.label}</span>
                        </button>
                    ))}
                </div>
            ) : (
                <div className="animate-pop-in bg-white/90 p-8 rounded-3xl shadow-2xl text-center max-w-sm">
                    <div className="mb-4 flex justify-center">{mood.icon}</div>
                    <h3 className="text-2xl font-bold text-gray-800 mb-2">{mood.label}?</h3>
                    <p className="text-gray-600 text-lg mb-6 leading-relaxed">{mood.msg}</p>
                    <button 
                        onClick={() => setMood(null)}
                        className="px-6 py-2 bg-gray-100 text-gray-600 rounded-full font-semibold hover:bg-gray-200 transition-colors cursor-pointer"
                    >
                        Check again
                    </button>
                </div>
            )}
        </div>
    );
};

// 5. Garden Date Scene 
const GardenDate = () => (
    <div className="relative w-full max-w-md h-80 flex items-end justify-center gap-8 filter drop-shadow-xl overflow-hidden rounded-3xl bg-green-100/20 border-4 border-white/50 backdrop-blur-sm">
        
        {/* Background Tulips (Static Layer) */}
        <div className="absolute inset-0 pointer-events-none opacity-60">
            {[...Array(25)].map((_, i) => (
                <Flower 
                    key={i} 
                    className={`absolute w-6 h-6 ${i % 3 === 0 ? 'text-yellow-500' : (i % 3 === 1 ? 'text-orange-400' : 'text-amber-500')} animate-pulse`}
                    style={{
                        left: `${Math.random() * 100}%`,
                        bottom: `${Math.random() * 45}%`,
                        animationDelay: `${Math.random() * 3}s`,
                        transform: `scale(${0.5 + Math.random() * 0.5})`
                    }} 
                />
            ))}
        </div>

        {/* Picnic Area */}
        <div className="absolute bottom-0 w-full h-16 bg-gradient-to-t from-green-800 to-green-600"></div>
        
        {/* Picnic Blanket */}
        <div className="absolute bottom-4 w-72 h-24 bg-red-100 rounded-lg shadow-lg flex items-center justify-center transform rotate-1">
             <div className="w-full h-full grid grid-cols-8 grid-rows-3 opacity-30">
                 {[...Array(24)].map((_, i) => <div key={i} className={`bg-red-400 ${i%2===0?'visible':'invisible'}`}></div>)}
             </div>
        </div>

        {/* Flower 1 (Left) */}
        <div className="relative z-10 flex flex-col items-center animate-bounce-gentle mb-6" style={{ animationDuration: '2s' }}>
            <div className="relative">
                 <Flower className="w-20 h-20 text-orange-500 fill-orange-200" />
                 <div className="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 bg-yellow-100 rounded-full p-1">
                    <Smile className="w-4 h-4 text-orange-900" />
                 </div>
            </div>
            <div className="h-8 w-1.5 bg-green-700"></div>
            {/* Hand holding coffee */}
            <div className="absolute top-12 -right-6">
                <div className="w-6 h-1 bg-green-700 absolute top-2 -left-2 rotate-12"></div>
                <Coffee className="w-6 h-6 text-amber-900 bg-white rounded-full p-1 border border-amber-900/20" />
            </div>
        </div>

        {/* Flower 2 (Right) */}
        <div className="relative z-10 flex flex-col items-center animate-bounce-gentle mb-6" style={{ animationDuration: '2.2s', animationDelay: '0.3s' }}>
            <div className="relative">
                 <Flower className="w-20 h-20 text-purple-500 fill-purple-200" />
                 <div className="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 bg-purple-100 rounded-full p-1">
                    <Smile className="w-4 h-4 text-purple-900" />
                 </div>
            </div>
            <div className="h-8 w-1.5 bg-green-700"></div>
            {/* Hand holding coffee */}
            <div className="absolute top-12 -left-6">
                <div className="w-6 h-1 bg-green-700 absolute top-2 -right-2 -rotate-12"></div>
                <Coffee className="w-6 h-6 text-amber-900 bg-white rounded-full p-1 border border-amber-900/20 transform scale-x-[-1]" />
            </div>
        </div>
        
        {/* "Playing" Element - Floating Music Notes */}
        <div className="absolute top-12 left-1/2 -translate-x-1/2 flex gap-4">
             <div className="animate-float text-purple-600 drop-shadow-sm"><Music className="w-6 h-6" /></div>
             <div className="animate-float text-pink-600 drop-shadow-sm" style={{ animationDelay: '0.7s' }}><Music className="w-4 h-4" /></div>
             <div className="animate-float text-blue-600 drop-shadow-sm" style={{ animationDelay: '1.2s' }}><Music className="w-5 h-5" /></div>
        </div>
    </div>
);

// 6. Coffee Scheduler
const CoffeeScheduler = ({ onSave }) => {
    const [scheduled, setScheduled] = useState(false);

    const handleSchedule = () => {
        setScheduled(true);
        onSave('Action', 'Scheduled Coffee');
    };

    return (
        <div className="flex flex-col items-center w-full max-w-md pointer-events-auto relative z-20">
            {!scheduled ? (
                <div className="bg-white p-8 rounded-3xl shadow-2xl text-center">
                    <div className="bg-amber-100 w-20 h-20 rounded-full flex items-center justify-center mx-auto mb-6">
                        <Coffee className="w-10 h-10 text-amber-700" />
                    </div>
                    <h2 className="text-2xl font-bold text-amber-900 mb-2">Coffee With Prachiii?</h2>
                    <p className="text-amber-700 mb-8">Hope it Happens Soon.</p>
                    <button 
                        onClick={handleSchedule}
                        className="w-full py-4 bg-amber-600 text-white rounded-xl font-bold text-lg hover:bg-amber-700 hover:scale-105 transition-all shadow-lg flex items-center justify-center gap-2 cursor-pointer"
                    >
                        <Calendar className="w-5 h-5" />
                        <span>Let's Plan It!</span>
                    </button>
                </div>
            ) : (
                <div className="animate-pop-in bg-white p-8 rounded-3xl shadow-2xl text-center border-4 border-amber-400">
                    <div className="w-24 h-24 mx-auto mb-4 relative">
                        <Star className="w-full h-full text-yellow-400 animate-spin-slow" />
                        <Coffee className="w-10 h-10 text-amber-700 absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2" />
                    </div>
                    <h2 className="text-3xl font-bold text-amber-600 mb-2">YAAAY!</h2>
                    <p className="text-gray-600 text-lg">Can't wait! It's going to be the best time. ☕✨</p>
                </div>
            )}
        </div>
    );
};

// 7. Big Happy Sun Scene
const BigHappySunScene = () => (
    <div className="relative w-full max-w-lg h-96 flex items-center justify-center">
        {/* Radiating Rays - HUGE */}
        <div className="absolute inset-0 animate-spin-veryslow">
            {[...Array(12)].map((_, i) => (
                <div 
                    key={i} 
                    className="absolute top-1/2 left-1/2 w-[150%] h-4 bg-yellow-400/30 rounded-full"
                    style={{ transform: `translate(-50%, -50%) rotate(${i * 30}deg)` }}
                />
            ))}
        </div>

        {/* Central Giant Sun */}
        <div className="relative z-10 animate-pulse-subtle">
            <Sun className="w-72 h-72 text-yellow-200 fill-yellow-400 drop-shadow-[0_0_50px_rgba(255,255,0,0.6)]" />
            
            {/* Happy Face Overlay */}
            <div className="absolute inset-0 flex items-center justify-center">
                <Smile className="w-48 h-48 text-yellow-800 opacity-80" />
            </div>
        </div>

        {/* Floating Sunflowers around */}
        {[...Array(6)].map((_, i) => (
            <div 
                key={i}
                className="absolute animate-bounce-gentle"
                style={{
                    top: `${50 + 40 * Math.sin(i * 60 * Math.PI / 180)}%`,
                    left: `${50 + 40 * Math.cos(i * 60 * Math.PI / 180)}%`,
                    animationDelay: `${i * 0.5}s`,
                    transform: 'translate(-50%, -50%)'
                }}
            >
                <Flower className="w-16 h-16 text-yellow-100 fill-orange-500 animate-spin-slow" />
            </div>
        ))}
    </div>
);


const Storyboard = () => {
  const [started, setStarted] = useState(false);
  const [currentSlide, setCurrentSlide] = useState(0);
  const [isLetterOpen, setIsLetterOpen] = useState(false);
  const [animating, setAnimating] = useState(false);
  const [effectKey, setEffectKey] = useState(0);
  const [user, setUser] = useState(null);
  const [showToast, setShowToast] = useState(false);

  // --- FIREBASE INIT ---
  useEffect(() => {
    const initAuth = async () => {
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
            await signInWithCustomToken(auth, __initial_auth_token);
        } else {
            await signInAnonymously(auth);
        }
    };
    initAuth();
    const unsubscribe = onAuthStateChanged(auth, setUser);
    return () => unsubscribe();
  }, []);

  // --- SAVE TO FIRESTORE (PUBLIC COLLECTION) ---
  const saveData = async (type, value) => {
      // Show visual feedback immediately
      setShowToast(true);
      setTimeout(() => setShowToast(false), 3000);

      if (!user) {
          console.warn("User not authenticated yet, retrying save...");
          // In a real app we might queue this, but for now we just warn
          return;
      }

      try {
          // Use a public collection so the creator can see the responses
          // Path: artifacts/{appId}/public/data/interactions
          await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'interactions'), {
              type: type,
              value: value,
              userId: user.uid, // Store who clicked it
              timestamp: serverTimestamp()
          });
          console.log("Saved to public cloud:", type, value);
      } catch (e) {
          console.error("Error saving data", e);
      }
  };

  const handleStart = () => {
    setAnimating(true);
    setTimeout(() => {
        setStarted(true);
        setAnimating(false);
        setEffectKey(prev => prev + 1);
    }, 600);
  };

  // --- MEMOIZED SLIDES TO PREVENT RE-RENDERS LOSING STATE ---
  const slides = useMemo(() => [
    {
      id: 0,
      title: "Checking In...",
      text: "",
      customVisual: <NeedsCheck onSave={saveData} />,
      bg: "from-indigo-600 via-purple-600 to-pink-500",
      accent: "text-white",
      particleType: "sunflower-storm"
    },
    {
      id: 1,
      title: "Mood Check",
      text: "How are you feeling right now?",
      customVisual: <MoodCheck onSave={saveData} />,
      bg: "from-sky-400 via-blue-500 to-indigo-600",
      accent: "text-blue-50",
      particleType: "sunflower-storm"
    },
    {
      id: 2,
      title: "I'm Always Here",
      text: "No matter the mood, no matter the time. If you need someone, just turn around. I've got your back.",
      customVisual: <Shield className="w-40 h-40 text-blue-200 animate-pulse" />,
      bg: "from-blue-600 via-cyan-600 to-teal-500",
      accent: "text-cyan-100",
      particleType: "sunflower-storm"
    },
    {
      id: 3,
      title: "Always here",
      text: "through all seasons and through all grief and happiness.",
      customVisual: <SnowmanScene />,
      bg: "from-violet-500 via-purple-500 to-fuchsia-500",
      accent: "text-purple-100",
      particleType: "snow-sunflower" // Mixed for winter theme
    },
    {
      id: 4,
      title: "Coffee?",
      text: "Coffee With Praachi pending, forgot the count.",
      customVisual: <FlowerCoffeeScene />,
      bg: "from-orange-400 via-amber-500 to-yellow-500", 
      accent: "text-orange-50",
      particleType: "sunflower-storm"
    },
    {
      id: 5,
      title: "Flowers?",
      text: "How could I forget Flowers, especially sunflowers.",
      customVisual: <GardenDate />,
      bg: "from-emerald-500 via-green-500 to-lime-500",
      accent: "text-green-50",
      particleType: "sunflower-storm" // New particle type
    },
    {
      id: 6,
      title: "Be Happy",
      text: "Just keep smiling, accha accha sochogi toh accha accha hoga.",
      customVisual: <BigHappySunScene />,
      bg: "from-orange-400 via-amber-500 to-yellow-500",
      accent: "text-yellow-50",
      particleType: "sunflower-storm"
    },
    {
      id: 7,
      title: "Coffee Time?",
      text: "Schedule Coffee With Prachiii soon or see me crying!!!!",
      customVisual: <CoffeeScheduler onSave={saveData} />,
      bg: "from-amber-700 via-orange-800 to-brown-900",
      accent: "text-amber-100",
      particleType: "sunflower-storm",
      isLast: true
    }
  ], [user]); // Re-create if user changes, but usually stable

  const activeSlide = slides[currentSlide] || slides[0];

  const nextSlide = () => {
    if (animating) return;

    if (currentSlide < slides.length - 1) {
      setAnimating(true);
      setTimeout(() => {
        setCurrentSlide(curr => curr + 1);
        setEffectKey(prev => prev + 1);
        setAnimating(false);
      }, 300);
    } else {
        setIsLetterOpen(true);
    }
  };

  const prevSlide = () => {
    if (animating) return; 

    if (currentSlide > 0) {
      setAnimating(true);
      setTimeout(() => {
        setCurrentSlide(curr => curr - 1);
        setEffectKey(prev => prev + 1);
        setAnimating(false);
      }, 300);
    }
  };

  // --- COMPONENT: Massive Storm Effects ---
  const FallingEffects = ({ type, triggerKey }) => {
    const particles = useMemo(() => {
        const count = type.includes('storm') || type.includes('shooting') ? 80 : 30;
        
        return [...Array(count)].map((_, i) => ({
            id: i,
            left: Math.random() * 100 + '%',
            top: type === 'shooting-stars' ? (Math.random() * -50 + '%') : (Math.random() * -100 + '%'),
            delay: Math.random() * 2 + 's',
            duration: type === 'shooting-stars' ? (Math.random() * 1 + 0.5 + 's') : (Math.random() * 3 + 4 + 's'),
            scale: Math.random() * 0.5 + 0.5,
            rotate: Math.random() * 360
        }));
    }, [triggerKey, type]);

    const getIcon = (index) => {
        switch(type) {
            case 'shooting-stars': return <Star className="w-full h-full text-yellow-100 fill-white drop-shadow-[0_0_8px_rgba(255,255,255,0.8)]" />;
            case 'flower-storm': return <Flower className="w-full h-full text-white/80 fill-white/40" />;
            case 'sunflower-storm': return <Sun className="w-full h-full text-yellow-200 fill-orange-400/50" />; 
            case 'heart-storm': return <Heart className="w-full h-full text-pink-200 fill-pink-400" />;
            case 'snow': return <Snowflake className="w-full h-full text-white/80" />;
            case 'snow-sunflower': return index % 2 === 0 ? <Snowflake className="w-full h-full text-white/80" /> : <Sun className="w-full h-full text-yellow-300" />;
            case 'tulip-storm': return index % 2 === 0 ? <Flower className="w-full h-full text-red-500 fill-red-300" /> : <Flower className="w-full h-full text-pink-500 fill-pink-300" />;
            case 'mixed-storm': return index % 2 === 0 ? <Flower className="w-full h-full text-pink-200" /> : <Flower className="w-full h-full text-red-200" />;
            default: return <Sparkles className="w-full h-full text-white/50" />;
        }
    };

    const getAnimationClass = () => {
        if (type === 'shooting-stars') return 'animate-shooting-star';
        return 'animate-fall';
    };

    return (
        <div className="absolute inset-0 overflow-hidden pointer-events-none z-0">
            {particles.map((p, i) => (
                <div
                    key={`${triggerKey}-${p.id}`}
                    className={`absolute ${getAnimationClass()} opacity-0`}
                    style={{
                        left: p.left,
                        top: p.top, 
                        width: type === 'shooting-stars' ? '40px' : '30px',
                        height: type === 'shooting-stars' ? '40px' : '30px',
                        animationDelay: p.delay,
                        animationDuration: p.duration,
                        transform: `scale(${p.scale}) rotate(${p.rotate}deg)`
                    }}
                >
                    {getIcon(i)}
                </div>
            ))}
        </div>
    );
  };

  const SunflowerGraphic = () => (
    <div className="relative flex items-center justify-center w-64 h-64 md:w-80 md:h-80">
        <div className="absolute inset-0 animate-spin-veryslow opacity-80">
            <Sun className="w-full h-full text-amber-200 blur-sm" />
        </div>
        <svg viewBox="0 0 200 200" className="relative z-10 w-48 h-48 md:w-56 md:h-56 drop-shadow-2xl animate-float">
            <defs>
                <linearGradient id="petalGradient" x1="0%" y1="0%" x2="100%" y2="100%">
                    <stop offset="0%" stopColor="#FCD34D" />
                    <stop offset="100%" stopColor="#F59E0B" />
                </linearGradient>
            </defs>
            <g className="origin-center animate-spin-slow">
                {[...Array(16)].map((_, i) => (
                    <ellipse 
                        key={i} 
                        cx="100" cy="35" rx="12" ry="35" 
                        fill="url(#petalGradient)" 
                        transform={`rotate(${i * 22.5} 100 100)`} 
                    />
                ))}
            </g>
            <circle cx="100" cy="100" r="30" fill="#78350F" stroke="#92400E" strokeWidth="2" />
            <circle cx="100" cy="100" r="25" fill="#92400E" className="opacity-50 animate-pulse" />
        </svg>
    </div>
  );

  // --- RENDER INTRO PAGE ---
  if (!started) {
    return (
      <div className={`relative w-full h-screen overflow-hidden font-sans text-white transition-opacity duration-700 bg-gradient-to-br from-yellow-400 via-orange-500 to-red-500 ${animating ? 'opacity-0' : 'opacity-100'}`}>
         <div className="absolute inset-0 overflow-hidden pointer-events-none">
             <div className="absolute top-0 left-0 w-full h-full opacity-30 bg-[url('https://www.transparenttextures.com/patterns/cubes.png')] mix-blend-overlay" />
             <FallingEffects type="sunflower-storm" triggerKey={0} />
         </div>

         <div className="flex flex-col items-center justify-center h-full px-6 text-center relative z-10">
            <div className="mb-8 scale-110 transform transition-transform hover:scale-125 duration-700">
                <SunflowerGraphic />
            </div>
            
            <h1 className="mb-4 text-5xl font-bold tracking-tight text-white md:text-7xl drop-shadow-lg font-display animate-slide-up">
                For You
            </h1>
            
            <p className="max-w-md mb-12 text-xl font-medium text-yellow-50 md:text-2xl drop-shadow-md animate-slide-up animation-delay-200">
                A little story about the warmth you bring to my life.
            </p>

            <button 
                onClick={handleStart}
                disabled={animating}
                className="group flex items-center gap-3 px-8 py-4 text-xl font-bold text-orange-600 transition-all bg-white rounded-full shadow-xl hover:shadow-2xl hover:scale-105 active:scale-95 animate-slide-up animation-delay-400 cursor-pointer"
            >
                <span>Begin</span>
                <ArrowRight className="w-6 h-6 transition-transform group-hover:translate-x-1" />
            </button>
         </div>
      </div>
    );
  }

  // --- RENDER MAIN STORYBOARD ---
  return (
    <div className={`relative w-full h-screen overflow-hidden font-sans text-white transition-colors duration-1000 bg-gradient-to-br ${activeSlide.bg} ${animating ? 'animate-fade-in' : ''}`}>
      
      <FallingEffects type={activeSlide.particleType} triggerKey={effectKey} />
      
      {/* Visual Content Container */}
      <div className={`relative z-10 flex flex-col items-center justify-center h-full px-12 text-center transition-opacity duration-500 transform ${animating ? 'opacity-0 scale-95' : 'opacity-100 scale-100'}`}>
        
        {/* Render the custom scene if available */}
        <div className="mb-4 drop-shadow-2xl filter transform scale-100 md:scale-110 pointer-events-auto z-20">
          {activeSlide.customVisual}
        </div>

        <h1 className="mb-2 text-3xl font-bold tracking-tight md:text-5xl drop-shadow-lg font-display relative z-20">
          {activeSlide.title}
        </h1>

        <p className={`max-w-md text-lg md:text-2xl font-light leading-relaxed drop-shadow-md ${activeSlide.accent} relative z-20`}>
          {activeSlide.text}
        </p>

        {/* Navigation Dots */}
        <div className="flex gap-3 mt-8 relative z-20">
          {slides.map((_, idx) => (
            <div 
              key={idx}
              className={`w-3 h-3 rounded-full transition-all duration-300 ${idx === currentSlide ? 'bg-white scale-125' : 'bg-white/40'}`}
            />
          ))}
        </div>

        {/* Arrows - Moved out of the way and high z-index */}
        <div className="absolute w-full px-4 md:px-8 flex justify-between top-1/2 -translate-y-1/2 pointer-events-none z-30">
             <button 
                onClick={prevSlide}
                disabled={currentSlide === 0 || animating}
                className={`p-3 rounded-full bg-white/10 hover:bg-white/20 backdrop-blur-sm transition-all ${currentSlide === 0 ? 'opacity-0' : 'opacity-100'} pointer-events-auto cursor-pointer shadow-lg`}
             >
                <ChevronLeft className="w-8 h-8" />
             </button>

             {/* Only show next arrow if it's NOT the last slide */}
             {currentSlide < slides.length - 1 && (
                 <button 
                    onClick={nextSlide}
                    disabled={animating}
                    className="p-3 rounded-full bg-white/10 hover:bg-white/20 backdrop-blur-sm transition-all pointer-events-auto animate-pulse-subtle cursor-pointer shadow-lg"
                 >
                    <ChevronRight className="w-8 h-8" />
                 </button>
             )}
        </div>
      </div>

      {/* Floating Message Button */}
      <div className="absolute bottom-6 right-6 z-40">
        <button
          onClick={() => setIsLetterOpen(true)}
          className="flex items-center gap-2 px-6 py-3 font-semibold text-pink-600 bg-white rounded-full shadow-lg hover:shadow-xl hover:scale-105 transition-all active:scale-95 group cursor-pointer"
        >
          <Heart className="w-5 h-5 fill-current group-hover:animate-ping" />
          <span>Read Letter</span>
        </button>
      </div>

      {/* Success Toast */}
      {showToast && (
          <div className="fixed top-10 left-1/2 transform -translate-x-1/2 bg-white/90 text-green-700 px-6 py-3 rounded-full shadow-2xl z-50 animate-pop-in flex items-center gap-2 backdrop-blur-md">
              <CheckCircle className="w-5 h-5" />
              <span className="font-bold">Saved!</span>
          </div>
      )}

      {/* Letter Modal */}
      <div 
        className={`fixed inset-0 z-50 flex items-end sm:items-center justify-center transition-opacity duration-500 ${isLetterOpen ? 'opacity-100 pointer-events-auto' : 'opacity-0 pointer-events-none'}`}
      >
        <div 
            className="absolute inset-0 bg-black/60 backdrop-blur-sm"
            onClick={() => setIsLetterOpen(false)}
        />

        <div 
            className={`relative w-full max-w-lg p-8 bg-[#fff9f0] sm:rounded-2xl rounded-t-3xl shadow-2xl transform transition-transform duration-500 ease-out ${isLetterOpen ? 'translate-y-0' : 'translate-y-full sm:translate-y-20'}`}
            style={{ maxHeight: '85vh', overflowY: 'auto' }}
        >
          <button 
            onClick={() => setIsLetterOpen(false)}
            className="absolute top-4 right-4 p-2 text-gray-400 hover:text-gray-600 transition-colors cursor-pointer"
          >
            <X className="w-6 h-6" />
          </button>

          <div className="flex flex-col items-center mb-6">
             <div className="p-3 mb-4 bg-pink-100 rounded-full">
                <Heart className="w-8 h-8 text-pink-500 fill-pink-500" />
             </div>
             <h2 className="text-2xl font-bold text-gray-800 font-serif">A Note for You</h2>
          </div>

          <div className="prose prose-pink prose-lg text-gray-600 font-serif leading-relaxed whitespace-pre-line">
            {MY_CUSTOM_MESSAGE}
          </div>

          <div className="mt-8 text-center">
            <button 
                onClick={() => setIsLetterOpen(false)}
                className="px-8 py-2 text-white bg-pink-500 rounded-full hover:bg-pink-600 transition-colors shadow-md cursor-pointer"
            >
                Close
            </button>
          </div>
        </div>
      </div>

      <style>{`
        /* --- General Animations --- */
        @keyframes float {
          0% { transform: translateY(0px) rotate(0deg); }
          50% { transform: translateY(-20px) rotate(10deg); }
          100% { transform: translateY(0px) rotate(0deg); }
        }
        .animate-float { animation: float 6s ease-in-out infinite; }
        
        @keyframes spin { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }
        .animate-spin-slow { animation: spin 8s linear infinite; }
        .animate-spin-veryslow { animation: spin 25s linear infinite; }
        
        @keyframes wiggle {
            0%, 100% { transform: rotate(-3deg); }
            50% { transform: rotate(3deg); }
        }
        .animate-wiggle { animation: wiggle 1s ease-in-out infinite; }
        
        .animate-pulse-subtle { animation: pulse-subtle 2s cubic-bezier(0.4, 0, 0.6, 1) infinite; }
        @keyframes pulse-subtle {
            0%, 100% { opacity: 1; }
            50% { opacity: .7; }
        }

        @keyframes dance {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            25% { transform: translateY(-10px) rotate(-5deg); }
            50% { transform: translateY(0) rotate(0deg); }
            75% { transform: translateY(-10px) rotate(5deg); }
        }
        .animate-dance { animation: dance 2s ease-in-out infinite; }

        @keyframes steam {
            0% { transform: translateY(0) scale(1); opacity: 0.6; }
            100% { transform: translateY(-20px) scale(1.5); opacity: 0; }
        }
        .animate-steam { animation: steam 2s ease-out infinite; }

        @keyframes clink {
            0% { transform: rotate(0deg) translateX(0); }
            50% { transform: rotate(15deg) translateX(5px); }
            100% { transform: rotate(0deg) translateX(0); }
        }
        .animate-clink { animation: clink 2s ease-in-out infinite; }
        
        @keyframes clink-mirror {
            0% { transform: rotate(0deg) translateX(0) scaleX(-1); }
            50% { transform: rotate(15deg) translateX(5px) scaleX(-1); }
            100% { transform: rotate(0deg) translateX(0) scaleX(-1); }
        }
        .animate-clink-mirror { animation: clink-mirror 2s ease-in-out infinite; }

        @keyframes pop-in {
            0% { transform: translate(-50%, -50%) rotate(0deg) scale(0); opacity: 0; }
            80% { transform: translate(-50%, -50%) rotate(0deg) scale(1.1); opacity: 1; }
            100% { opacity: 1; }
        }
        .animate-pop-in { animation: pop-in 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards; }

        /* --- New Garden Animations --- */
        @keyframes spring-up {
            0% { transform: scale(0); opacity: 0; }
            60% { transform: scale(1.2); opacity: 1; }
            100% { transform: scale(1); opacity: 1; }
        }
        .animate-spring-up { animation: spring-up 0.6s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards; }

        @keyframes sway {
            0%, 100% { transform: rotate(-10deg); }
            50% { transform: rotate(10deg); }
        }
        .animate-sway { animation: sway 3s ease-in-out infinite; }
        
        @keyframes bounce-gentle {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }
        .animate-bounce-gentle { animation: bounce-gentle 2s ease-in-out infinite; }

        /* --- Falling Flower/Heart Animation --- */
        @keyframes fall {
            0% { transform: translateY(-20px) rotate(0deg) translateX(0px); opacity: 0; }
            10% { opacity: 1; }
            25% { transform: translateY(25vh) rotate(90deg) translateX(15px); }
            50% { transform: translateY(50vh) rotate(180deg) translateX(-15px); }
            75% { transform: translateY(75vh) rotate(270deg) translateX(15px); }
            100% { transform: translateY(110vh) rotate(360deg) translateX(0px); opacity: 0; }
        }
        .animate-fall {
            animation-name: fall;
            animation-timing-function: linear;
            animation-fill-mode: forwards;
        }

        /* --- Shooting Star Animation --- */
        @keyframes shooting {
            0% { transform: translateX(0) translateY(0) rotate(-45deg) scale(1); opacity: 0; }
            10% { opacity: 1; }
            100% { transform: translateX(-150vh) translateY(150vh) rotate(-45deg) scale(0.5); opacity: 0; }
        }
        .animate-shooting-star {
            animation-name: shooting;
            animation-timing-function: ease-out;
            animation-fill-mode: forwards;
        }

        .font-display { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
        .animate-fade-in { animation: fadeIn 1s ease-out forwards; }
        
        /* Intro Animations */
        .animate-slide-up { animation: slideUp 1s ease-out forwards; opacity: 0; transform: translateY(20px); }
        .animation-delay-200 { animation-delay: 0.2s; }
        .animation-delay-400 { animation-delay: 0.4s; }
        @keyframes slideUp { to { opacity: 1; transform: translateY(0); } }
      `}</style>
    </div>
  );
};

export default Storyboard;

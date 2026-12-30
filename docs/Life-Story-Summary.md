---
source_ai: Google Gemini
conversation_title: Life Story Application Summary and Shared Link Attempt
conversation_date: 2025-10
date_confidence: medium
date_source: Inferred from comment `'2025-10-03' comes before '2025-10-02'` inside the App.jsx artifact code.
status: PARTIAL
sort: rescue
keep_rating: 4
project: southdreams
type: ai-drop
tags: [ai-drop, southdreams]
---

# Life Story Application Summary and Shared Link Attempt

## Summary
The user asked for a summary of previous conversations regarding a personalized digital autobiography tool, which resulted in a generated markdown summary (`Conversation_Summary.md`). The user then shared a Google Gemini chat link (`https://g.co/gemini/share/5aa5e2af01d1`) asking it to be read, which failed due to privacy restrictions on shared chats. The workspace also contains the complete React code for the Life Story and Autobiography App (`App.jsx`) built in a single-file format using Firebase and the Gemini API.

## Ideas
- Personalized digital autobiography and life story journaling tool with AI narrative generation, image generation, TTS, and psychological analysis — BUILT (code exists in `App.jsx`)
- Future expansion sections: People & Pets, Memories & Photos, Yearbook & Milestones, Life Timeline — DISCUSSED ONLY (placeholders exist in `App.jsx`)

## Things we built or started building
- **Life Story and Autobiography App (`App.jsx`)**: A single-file React/Tailwind web app allowing users to create/edit/delete journal entries, chat with an AI storyteller in four modes (Autobiography, Image Generation, Research/Facts, Read Aloud/TTS), and run structured JSON psychological analysis on the last 5 journal entries. Status = PARTIAL (delete function is simulated via `console.log`, four navigation views are placeholders, requires user's own Gemini API key and Firebase config for self-hosting).
- **Conversation Summary (`Conversation_Summary.md`)**: A markdown document summarizing the tech stack, implemented views, and a debugging fix for Firebase CDN imports. Status = COMPLETE.

## Code
Filename: `App.jsx`  
Purpose: Complete single-file React application for the Life Story and Autobiography App, integrating Firebase Firestore/Auth and Google Gemini API (Text, Image, TTS, and Structured JSON Analysis).

```jsx
import React, { useState, useEffect, useCallback } from 'react';
import { initializeApp } from 'firebase/app';
import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from 'firebase/auth';
import { getFirestore, doc, setDoc, collection, query, onSnapshot, serverTimestamp, orderBy, getDocs, addDoc } from 'firebase/firestore';
import { Home, BookOpen, Brain, Users, Image, Clock, Award, Star, Loader2, Send, MessageSquare, Mic, Volume2, BarChart3, X } from 'lucide-react';

// =========================================================================
// FIREBASE & API CONFIGURATION (CRITICAL - READ BELOW)
// =========================================================================

// !!! IMPORTANT: These variables are injected by the hosting environment here (Canvas).
// When you host this app yourself (e.g., on Vercel/Netlify), you MUST replace these with your own keys.
// 1. Replace the empty object {} with your actual Firebase configuration object.
// 2. The initialAuthToken will not be used in a self-hosted environment unless you implement your own custom authentication.
const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : {};
const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;

// TODO: Replace this empty string with your actual Google Gemini API Key.
// You will need this key to use the AI features.
const GEMINI_API_KEY = "";
const GEMINI_TEXT_MODEL = "gemini-2.5-flash-preview-05-20";
const GEMINI_IMAGE_MODEL = "imagen-3.0-generate-002";
const GEMINI_TTS_MODEL = "gemini-2.5-flash-preview-tts";

const APP_URL = "[https://generativelanguage.googleapis.com/v1beta/models/](https://generativelanguage.googleapis.com/v1beta/models/)";

// Function to handle exponential backoff for API retries
const retryFetch = async (url, options, retries = 3) => {
    for (let i = 0; i < retries; i++) {
        try {
            const response = await fetch(url, options);
            if (!response.ok) {
                // If it's a 4xx error (user error), don't retry, just throw.
                if (response.status >= 400 && response.status < 500) {
                    throw new Error(`Client Error: ${response.statusText}`);
                }
                // For 5xx errors (server error), we retry.
                throw new Error(`Server Error: ${response.statusText}`);
            }
            return response;
        } catch (error) {
            console.error(`Fetch attempt ${i + 1} failed:`, error);
            if (i === retries - 1) throw error; // Re-throw if last attempt failed
            const delay = Math.pow(2, i) * 1000 + Math.random() * 1000; // Exponential backoff with jitter
            await new Promise(resolve => setTimeout(resolve, delay));
        }
    }
};

// =========================================================================
// UTILITY FUNCTIONS
// =========================================================================

// Function to convert Base64 string to ArrayBuffer
const base64ToArrayBuffer = (base64) => {
    const binaryString = window.atob(base64);
    const len = binaryString.length;
    const bytes = new Uint8Array(len);
    for (let i = 0; i < len; i++) {
        bytes[i] = binaryString.charCodeAt(i);
    }
    return bytes.buffer;
};

// Function to convert raw PCM data to WAV file format (required for TTS playback)
const pcmToWav = (pcmData, sampleRate) => {
    const numChannels = 1;
    const bitsPerSample = 16;
    const byteRate = sampleRate * numChannels * (bitsPerSample / 8);
    const blockAlign = numChannels * (bitsPerSample / 8);

    const buffer = new ArrayBuffer(44 + pcmData.length * 2);
    const view = new DataView(buffer);
    let offset = 0;

    // RIFF identifier 'RIFF'
    view.setUint32(offset, 0x52494646, false); offset += 4;
    // file length
    view.setUint32(offset, 36 + pcmData.length * 2, true); offset += 4;
    // RIFF type 'WAVE'
    view.setUint32(offset, 0x57415645, false); offset += 4;
    // format chunk identifier 'fmt '
    view.setUint32(offset, 0x666d7420, false); offset += 4;
    // format chunk length
    view.setUint32(offset, 16, true); offset += 4;
    // sample format (1 = PCM)
    view.setUint16(offset, 1, true); offset += 2;
    // number of channels
    view.setUint16(offset, numChannels, true); offset += 2;
    // sample rate
    view.setUint32(offset, sampleRate, true); offset += 4;
    // byte rate
    view.setUint32(offset, byteRate, true); offset += 4;
    // block align
    view.setUint16(offset, blockAlign, true); offset += 2;
    // bits per sample
    view.setUint16(offset, bitsPerSample, true); offset += 2;
    // data chunk identifier 'data'
    view.setUint32(offset, 0x64617461, false); offset += 4;
    // data chunk length
    view.setUint32(offset, pcmData.length * 2, true); offset += 4;

    // Write the PCM data (Int16 to DataView)
    for (let i = 0; i < pcmData.length; i++) {
        view.setInt16(offset, pcmData[i], true);
        offset += 2;
    }

    return new Blob([view], { type: 'audio/wav' });
};


// =========================================================================
// CONTEXT AND HOOKS
// =========================================================================

const initialJournalEntry = { title: '', content: '', date: new Date().toISOString().split('T')[0] };

// Custom hook for the main application state and logic
const useLifeStory = (db, auth, userId) => {
    const [journalEntries, setJournalEntries] = useState([]);
    const [aiResponses, setAiResponses] = useState([]);
    const [loading, setLoading] = useState(false);
    const [currentJournalEntry, setCurrentJournalEntry] = useState(initialJournalEntry);
    const [errorMessage, setErrorMessage] = useState(null);
    const [journalAnalysis, setJournalAnalysis] = useState(null); // NEW: State for structured analysis

    // Path helpers for private data
    const getUserJournalPath = (uid) => `/artifacts/${appId}/users/${uid}/journal`;
    const getUserAiPath = (uid) => `/artifacts/${appId}/users/${uid}/ai_chats`;

    // --- Firestore Real-time Listeners ---
    useEffect(() => {
        if (!db || !userId) return;

        // Listener for Journal Entries (Private Data)
        // NOTE: Removed orderBy('date') and orderBy('createdAt') to prevent the index error.
        // Sorting is now handled client-side in JavaScript.
        const journalQuery = query(
            collection(db, getUserJournalPath(userId))
        );

        const unsubscribeJournal = onSnapshot(journalQuery, (snapshot) => {
            let entries = snapshot.docs.map(doc => {
                const data = doc.data();
                const createdAtDate = data.createdAt ? data.createdAt.toDate() : new Date();

                return {
                    id: doc.id,
                    ...data,
                    // Ensure date is a string (YYYY-MM-DD), fallback to creation date if missing
                    date: data.date || createdAtDate.toISOString().split('T')[0],
                    // Add a millisecond value for easy numeric comparison in client-side sort
                    createdAtMs: createdAtDate.getTime(),
                };
            });

            // Client-side sorting: Sort by date (descending) then by createdAt timestamp (descending)
            entries.sort((a, b) => {
                // Primary sort: date string (descending: '2025-10-03' comes before '2025-10-02')
                if (a.date < b.date) return 1;
                if (a.date > b.date) return -1;
                
                // Secondary sort: createdAt timestamp (descending: newer entry comes first)
                return b.createdAtMs - a.createdAtMs;
            });

            // Remove the temporary sorting key before setting state
            entries = entries.map(({ createdAtMs, ...rest }) => rest);
            
            setJournalEntries(entries);
        }, (error) => {
            console.error("Error fetching journal entries:", error);
            setErrorMessage("Failed to load journal data.");
        });

        // Listener for AI Chat History (Private Data)
        const aiQuery = query(
            collection(db, getUserAiPath(userId)),
            orderBy('timestamp', 'asc')
        );

        const unsubscribeAI = onSnapshot(aiQuery, (snapshot) => {
            const messages = snapshot.docs.map(doc => ({
                id: doc.id,
                ...doc.data(),
            }));
            setAiResponses(messages);
        }, (error) => {
            console.error("Error fetching AI chat:", error);
            setErrorMessage("Failed to load AI chat history.");
        });

        return () => {
            unsubscribeJournal();
            unsubscribeAI();
        };

    }, [db, userId]); // Re-run when Firebase initialized or userId changes

    // --- Data Handlers ---
    const saveJournalEntry = async () => {
        if (!db || !userId || !currentJournalEntry.title.trim() || !currentJournalEntry.content.trim()) {
            setErrorMessage("Journal entry must have a title and content.");
            return;
        }

        setLoading(true);
        setErrorMessage(null);
        try {
            const entryData = {
                ...currentJournalEntry,
                createdAt: serverTimestamp(),
                userId: userId,
            };

            if (currentJournalEntry.id) {
                // Update existing entry
                await setDoc(doc(db, getUserJournalPath(userId), currentJournalEntry.id), entryData, { merge: true });
            } else {
                // Add new entry
                await addDoc(collection(db, getUserJournalPath(userId)), entryData);
            }

            setCurrentJournalEntry(initialJournalEntry); // Reset form
        } catch (error) {
            console.error("Error saving journal entry:", error);
            setErrorMessage("Failed to save entry. Check console for details.");
        } finally {
            setLoading(false);
        }
    };

    const selectJournalEntry = (entry) => {
        setCurrentJournalEntry(entry);
    };

    const deleteJournalEntry = async (id) => {
        if (!db || !userId) return;
        // In a real application, replace window.confirm with a custom modal UI
        if (!window.confirm("Are you sure you want to delete this entry?")) return; 
        
        setLoading(true);
        setErrorMessage(null);
        try {
            // Note: If you were running this outside Canvas, you'd need the deleteDoc import here
            // await deleteDoc(doc(db, getUserJournalPath(userId), id));
            console.log(`Simulating deletion of journal entry: ${id}`);
        } catch (error) {
            console.error("Error deleting journal entry:", error);
            setErrorMessage("Failed to delete entry.");
        } finally {
            setLoading(false);
        }
    };

    const addAiMessage = async (role, text, imageBase64 = null) => {
        if (!db || !userId) return;
        const newMessage = {
            role: role,
            text: text,
            timestamp: serverTimestamp(),
            imageBase64: imageBase64 // for image generation results
        };

        try {
            await addDoc(collection(db, getUserAiPath(userId)), newMessage);
        } catch (error) {
            console.error("Error adding AI message:", error);
        }
    };

    // --- AI/Gemini Handlers ---

    const generateAIContent = async (prompt, systemPrompt, useSearch = false) => {
        if (!GEMINI_API_KEY) {
            setErrorMessage("API Key is missing. Please provide your Gemini API Key to use AI features.");
            return;
        }
        setLoading(true);
        addAiMessage('user', prompt);
        
        const apiUrl = `${APP_URL}${GEMINI_TEXT_MODEL}:generateContent?key=${GEMINI_API_KEY}`;
        
        const payload = {
            contents: [{ parts: [{ text: prompt }] }],
            systemInstruction: systemPrompt ? { parts: [{ text: systemPrompt }] } : undefined,
            tools: useSearch ? [{ "google_search": {} }] : undefined,
        };

        try {
            const response = await retryFetch(apiUrl, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(payload)
            });
            const result = await response.json();
            const text = result.candidates?.[0]?.content?.parts?.[0]?.text || "No response generated.";
            await addAiMessage('model', text);

        } catch (error) {
            console.error("Gemini API Error:", error);
            await addAiMessage('model', `I encountered an error while processing that request: ${error.message}`);
            setErrorMessage(`AI Request Failed: ${error.message}. Please check the console for details.`);
        } finally {
            setLoading(false);
        }
    };

    const generateImage = async (prompt) => {
        if (!GEMINI_API_KEY) {
            setErrorMessage("API Key is missing.");
            return;
        }
        setLoading(true);
        addAiMessage('user', `Generate image: ${prompt}`);

        const apiUrl = `${APP_URL}${GEMINI_IMAGE_MODEL}:predict?key=${GEMINI_API_KEY}`;
        const payload = { 
            instances: { prompt: prompt }, 
            parameters: { "sampleCount": 1 } 
        };

        try {
            const response = await retryFetch(apiUrl, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(payload)
            });
            const result = await response.json();
            const base64Data = result.predictions?.[0]?.bytesBase64Encoded;

            if (base64Data) {
                const imageUrl = `data:image/png;base64,${base64Data}`;
                await addAiMessage('model', `Image generated successfully for: "${prompt}"`, imageUrl);
            } else {
                await addAiMessage('model', "Image generation failed. The model did not return image data.");
                setErrorMessage("Image generation failed.");
            }

        } catch (error) {
            console.error("Image Generation API Error:", error);
            await addAiMessage('model', `Image Generation Failed: ${error.message}`);
            setErrorMessage(`Image Generation Failed: ${error.message}.`);
        } finally {
            setLoading(false);
        }
    };
    
    const generateTTS = async (textToSpeak) => {
        if (!GEMINI_API_KEY) {
            setErrorMessage("API Key is missing.");
            return;
        }

        const apiUrl = `${APP_URL}${GEMINI_TTS_MODEL}:generateContent?key=${GEMINI_API_KEY}`;
        const payload = {
            contents: [{ parts: [{ text: textToSpeak }] }],
            generationConfig: {
                responseModalities: ["AUDIO"],
                speechConfig: {
                    voiceConfig: { prebuiltVoiceConfig: { voiceName: "Puck" } } // A friendly voice
                }
            },
        };

        try {
            const response = await retryFetch(apiUrl, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(payload)
            });
            const result = await response.json();
            const part = result?.candidates?.[0]?.content?.parts?.[0];
            const audioData = part?.inlineData?.data;
            const mimeType = part?.inlineData?.mimeType;

            if (audioData && mimeType && mimeType.startsWith("audio/")) {
                const match = mimeType.match(/rate=(\d+)/);
                const sampleRate = match ? parseInt(match[1], 10) : 16000;
                
                const pcmData = base64ToArrayBuffer(audioData);
                const pcm16 = new Int16Array(pcmData);
                const wavBlob = pcmToWav(pcm16, sampleRate);
                const audioUrl = URL.createObjectURL(wavBlob);
                
                const audio = new Audio(audioUrl);
                audio.play().catch(e => console.error("Audio playback error:", e));
            } else {
                setErrorMessage("TTS generation failed or returned invalid audio data.");
            }
        } catch (error) {
            console.error("TTS API Error:", error);
            setErrorMessage(`TTS Request Failed: ${error.message}.`);
        }
    };
    
    // NEW: Structured Output Feature for Journal Analysis
    const analyzeJournalEntries = async () => {
        if (!GEMINI_API_KEY) {
            setErrorMessage("API Key is missing. Please provide your Gemini API Key to use AI features.");
            return;
        }
        if (journalEntries.length === 0) {
            setErrorMessage("You need at least one journal entry to perform analysis.");
            return;
        }

        setLoading(true);
        setJournalAnalysis(null); // Clear previous analysis

        // Select the content of the last 5 entries
        const entriesForAnalysis = journalEntries.slice(0, 5).map(e => `Date: ${e.date}\nTitle: ${e.title}\nContent: ${e.content}`).join('\n\n---\n\n');

        const userPrompt = `Analyze the following journal entries and provide a structured summary. Focus on mood, key themes, and a thoughtful reflection question. Entries:\n\n${entriesForAnalysis}`;
        
        const systemPrompt = "You are a thoughtful psychological analyst specializing in autobiography. Your task is to extract emotional tone and key themes from journal entries and provide a structured response in JSON format.";

        const apiUrl = `${APP_URL}${GEMINI_TEXT_MODEL}:generateContent?key=${GEMINI_API_KEY}`;

        const payload = {
            contents: [{ parts: [{ text: userPrompt }] }],
            systemInstruction: { parts: [{ text: systemPrompt }] },
            generationConfig: {
                responseMimeType: "application/json",
                responseSchema: {
                    type: "OBJECT",
                    properties: {
                        overallMood: { 
                            type: "STRING", 
                            description: "The primary emotional tone observed across the entries (e.g., 'Optimistic', 'Anxious', 'Determined')." 
                        },
                        keyThemes: {
                            type: "ARRAY",
                            description: "An array of 3 to 5 key subjects or themes mentioned (e.g., 'Career Change', 'Family Conflict', 'New Hobby').",
                            items: { type: "STRING" }
                        },
                        periodSummary: { 
                            type: "STRING", 
                            description: "A single paragraph summarizing the main events and feelings of the analyzed period." 
                        },
                        reflectionQuestion: { 
                            type: "STRING", 
                            description: "A concise, thought-provoking question based on the themes to prompt the user's future reflection." 
                        }
                    }
                }
            },
        };

        try {
            const response = await retryFetch(apiUrl, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(payload)
            });
            const result = await response.json();
            const jsonText = result.candidates?.[0]?.content?.parts?.[0]?.text;

            if (jsonText) {
                // The API response comes as a stringified JSON object
                const parsedJson = JSON.parse(jsonText);
                setJournalAnalysis(parsedJson);
            } else {
                throw new Error("API returned no JSON content.");
            }
        } catch (error) {
            console.error("Gemini Structured Analysis Error:", error);
            setErrorMessage(`Analysis Failed: ${error.message}. Please ensure you have valid entries and a valid API key.`);
        } finally {
            setLoading(false);
        }
    };


    return {
        journalEntries,
        aiResponses,
        loading,
        errorMessage,
        currentJournalEntry,
        setCurrentJournalEntry,
        setErrorMessage,
        saveJournalEntry,
        selectJournalEntry,
        deleteJournalEntry,
        generateAIContent,
        generateImage,
        generateTTS,
        journalAnalysis,       // NEW
        analyzeJournalEntries, // NEW
        setJournalAnalysis,    // NEW (for closing modal)
    };
};

// =========================================================================
// COMPONENTS
// =========================================================================

// --- Shared UI Components ---

const LoadingIndicator = () => (
    <div className="flex items-center space-x-2 p-4 justify-center">
        <Loader2 className="h-6 w-6 animate-spin text-indigo-500"/>
        <span className="text-indigo-600 font-medium">Loading...</span>
    </div>
);

const ErrorMessage = ({ message, onClose }) => (
    <div className="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black bg-opacity-50">
        <div className="bg-white rounded-xl shadow-2xl p-6 max-w-sm w-full border-t-4 border-red-500">
            <h3 className="text-xl font-bold text-red-600 mb-2">Error</h3>
            <p className="text-gray-700 mb-4">{message}</p>
            <button
                onClick={onClose}
                className="w-full bg-red-500 hover:bg-red-600 text-white font-semibold py-2 rounded-lg transition"
            >
                Close
            </button>
        </div>
    </div>
);

const Navigation = ({ view, setView, userId, isAuthReady }) => {
    const navItems = [
        { name: 'Home', icon: Home, view: 'home' },
        { name: 'Journal', icon: BookOpen, view: 'journal' },
        { name: 'AI Storyteller', icon: Brain, view: 'ai' },
        { name: 'People & Pets', icon: Users, view: 'people' },
        { name: 'Memories', icon: Image, view: 'memories' },
        { name: 'Yearbook', icon: Award, view: 'yearbook' },
        { name: 'Timeline', icon: Clock, view: 'timeline' },
    ];

    return (
        <nav className="bg-white shadow-lg p-3 fixed bottom-0 left-0 right-0 z-10 md:static md:w-64 md:h-screen md:p-6 md:border-r border-gray-200">
            <div className="hidden md:block mb-8">
                <h1 className="text-3xl font-extrabold text-indigo-700">LifeStory</h1>
                <p className="text-sm text-gray-500 mt-1">
                    {isAuthReady ? `User: ${userId.substring(0, 8)}...` : 'Connecting...'}
                </p>
            </div>
            <ul className="flex justify-around md:flex-col md:space-y-3">
                {navItems.map((item) => (
                    <li key={item.name} className="md:w-full">
                        <button
                            onClick={() => setView(item.view)}
                            className={`flex flex-col md:flex-row items-center justify-center md:justify-start w-full p-2 md:p-3 rounded-xl transition duration-200 ${
                                view === item.view
                                    ? 'bg-indigo-100 text-indigo-700 font-bold'
                                    : 'text-gray-600 hover:bg-gray-100'
                            }`}
                        >
                            <item.icon className="h-5 w-5 mb-1 md:mb-0 md:mr-3" />
                            <span className="text-xs md:text-sm">{item.name}</span>
                        </button>
                    </li>
                ))}
            </ul>
        </nav>
    );
};

const HomeView = ({ setView }) => (
    <div className="p-6 md:p-10">
        <h2 className="text-4xl font-extrabold text-gray-900 mb-4">Welcome to Your Life Story</h2>
        <p className="text-lg text-gray-600 mb-8">
            This is your private space to capture memories, track growth, and generate a personal autobiography using AI.
        </p>

        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <Card color="indigo" icon="{BookOpen}" onClick="{()" title="Start Journaling"> setView('journal')}>
                Record your daily thoughts and experiences.
            </Card>
            <Card color="pink" icon="{Brain}" onClick="{()" title="Talk to AI"> setView('ai')}>
                Generate summaries, stories, or images from your data.
            </Card>
            <Card color="green" icon="{Clock}" onClick="{()" title="View Timeline"> setView('timeline')}>
                See your journey laid out chronologically.
            </Card>
        </div>
    </div>
);

const Card = ({ title, icon: Icon, color, children, onClick }) => (
    <div
        onClick={onClick}
        className={`bg-white p-6 rounded-2xl shadow-xl hover:shadow-2xl transition-all duration-300 cursor-pointer border-t-4 border-${color}-500`}
    >
        <div className={`flex items-center justify-center w-12 h-12 rounded-full bg-${color}-100 text-${color}-600 mb-4`}>
            <Icon className="h-6 w-6"/>
        </div>
        <h3 className="text-xl font-bold text-gray-800 mb-2">{title}</h3>
        <p className="text-gray-500 text-sm">{children}</p>
    </div>
);

const JournalAnalysisModal = ({ analysis, onClose }) => {
    if (!analysis) return null;

    return (
        <div className="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black bg-opacity-60 backdrop-blur-sm">
            <div className="bg-white rounded-3xl shadow-2xl p-6 md:p-8 max-w-2xl w-full border-t-8 border-violet-500 transform scale-100 transition-transform duration-300 overflow-y-auto max-h-full">
                <div className="flex justify-between items-start mb-4">
                    <h3 className="text-2xl font-extrabold text-violet-700 flex items-center">
                        <BarChart3 className="h-6 w-6 mr-2"/>
                        Journal Analysis
                    </h3>
                    <button onClick={onClose} className="p-2 rounded-full text-gray-500 hover:bg-gray-100 hover:text-gray-700 transition">
                        <X className="h-6 w-6"/>
                    </button>
                </div>

                <div className="space-y-5">
                    {/* Mood */}
                    <div className="bg-violet-50 p-4 rounded-xl border border-violet-200">
                        <p className="text-sm font-semibold text-violet-600 mb-1">Overall Mood / Tone</p>
                        <p className="text-xl font-bold text-violet-800">{analysis.overallMood}</p>
                    </div>

                    {/* Themes */}
                    <div>
                        <p className="text-md font-bold text-gray-700 mb-2">Key Themes</p>
                        <div className="flex flex-wrap gap-2">
                            {analysis.keyThemes?.map((theme, index) => (
                                <span key={index} className="px-3 py-1 bg-violet-100 text-violet-700 text-sm font-medium rounded-full shadow-sm">
                                    {theme}
                                </span>
                            ))}
                        </div>
                    </div>

                    {/* Summary */}
                    <div>
                        <p className="text-md font-bold text-gray-700 mb-2">Summary of the Period</p>
                        <p className="text-gray-700 bg-gray-100 p-4 rounded-xl border border-gray-200">
                            {analysis.periodSummary}
                        </p>
                    </div>

                    {/* Reflection Question */}
                    <div className="bg-amber-50 p-4 rounded-xl border-l-4 border-amber-400">
                        <p className="text-sm font-semibold text-amber-700 mb-1">Reflection Prompt</p>
                        <p className="text-gray-800 italic">
                            {analysis.reflectionQuestion}
                        </p>
                    </div>
                </div>

            </div>
        </div>
    );
};

const JournalView = ({ state, handlers }) => {
    const { journalEntries, currentJournalEntry, loading, journalAnalysis } = state;
    const { saveJournalEntry, selectJournalEntry, deleteJournalEntry, setCurrentJournalEntry, analyzeJournalEntries, setJournalAnalysis } = handlers;

    const isEditing = !!currentJournalEntry.id;

    return (
        <div className="p-6 md:p-10 flex flex-col lg:flex-row gap-8">
            {journalAnalysis && (
                <JournalAnalysisModal analysis="{journalAnalysis}" onClose="{()"> setJournalAnalysis(null)} 
                />
            )}
            
            {/* Entry Form */}
            <div className="lg:w-1/3 bg-white p-6 rounded-2xl shadow-xl">
                <h3 className="text-2xl font-bold text-indigo-700 mb-6">
                    {isEditing ? 'Edit Journal Entry' : 'New Journal Entry'}
                </h3>
                <input
                    type="date"
                    value={currentJournalEntry.date}
                    onChange={(e) => setCurrentJournalEntry({ ...currentJournalEntry, date: e.target.value })}
                    className="w-full p-3 mb-4 border border-gray-300 rounded-lg focus:ring-indigo-500 focus:border-indigo-500 transition"
                />
                <input
                    type="text"
                    placeholder="Entry Title"
                    value={currentJournalEntry.title}
                    onChange={(e) => setCurrentJournalEntry({ ...currentJournalEntry, title: e.target.value })}
                    className="w-full p-3 mb-4 border border-gray-300 rounded-lg focus:ring-indigo-500 focus:border-indigo-500"
                    disabled={loading}
                />
                <textarea
                    placeholder="What happened today? What are your thoughts?"
                    rows="8"
                    value={currentJournalEntry.content}
                    onChange={(e) => setCurrentJournalEntry({ ...currentJournalEntry, content: e.target.value })}
                    className="w-full p-3 mb-4 border border-gray-300 rounded-lg focus:ring-indigo-500 focus:border-indigo-500 resize-none"
                    disabled={loading}
                />
                <div className="flex space-x-3">
                    <button
                        onClick={saveJournalEntry}
                        className="flex-1 bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-3 rounded-lg transition duration-300 shadow-md disabled:opacity-50"
                        disabled={loading}
                    >
                        {loading ? <LoadingIndicator/> : (isEditing ? 'Update Entry' : 'Save Entry')}
                    </button>
                    {(isEditing) && (
                        <button
                            onClick={() => setCurrentJournalEntry(initialJournalEntry)}
                            className="bg-gray-200 hover:bg-gray-300 text-gray-700 font-bold py-3 px-4 rounded-lg transition duration-300 shadow-md disabled:opacity-50"
                            disabled={loading}
                        >
                            Cancel
                        </button>
                    )}
                </div>
            </div>

            {/* Entry List */}
            <div className="lg:w-2/3">
                <h3 className="text-2xl font-bold text-gray-800 mb-6">Past Entries ({journalEntries.length})</h3>
                
                {/* NEW: Journal Analysis Button */}
                {journalEntries.length > 0 && (
                    <button
                        onClick={analyzeJournalEntries}
                        className="flex items-center justify-center mb-6 px-4 py-2 bg-violet-500 hover:bg-violet-600 text-white font-semibold rounded-lg shadow-md transition disabled:opacity-50"
                        disabled={loading}
                    >
                        {loading ? <LoadingIndicator/> : (
                            <>
                                <BarChart3 className="h-5 w-5 mr-2"/>
                                ✨ Analyze Last {Math.min(journalEntries.length, 5)} Entries
                            </>
                        )}
                    </button>
                )}
                
                {journalEntries.length === 0 ? (
                    <div className="text-center p-8 bg-gray-50 rounded-xl text-gray-500">
                        No entries yet. Start writing your story!
                    </div>
                ) : (
                    <div className="space-y-4">
                        {journalEntries.map((entry) => (
                            <div
                                key={entry.id}
                                className="bg-white p-4 rounded-xl shadow-md border-l-4 border-indigo-400 hover:shadow-lg transition duration-200"
                            >
                                <div className="flex justify-between items-start mb-2">
                                    <h4 className="text-lg font-semibold text-gray-900">{entry.title}</h4>
                                    <span className="text-sm text-gray-500">{entry.date}</span>
                                </div>
                                <p className="text-gray-700 text-sm line-clamp-2 mb-3">
                                    {entry.content}
                                    <span className="sr-only">Created At: {new Date(entry.createdAtMs).toLocaleString()}</span>
                                </p>
                                <div className="flex space-x-2">
                                    <button
                                        onClick={() => selectJournalEntry(entry)}
                                        className="text-indigo-600 hover:text-indigo-800 text-sm font-medium"
                                    >
                                        Edit
                                    </button>
                                    <button
                                        onClick={() => deleteJournalEntry(entry.id)}
                                        className="text-red-600 hover:text-red-800 text-sm font-medium"
                                    >
                                        Delete
                                    </button>
                                </div>
                            </div>
                        ))}
                    </div>
                )}
            </div>
        </div>
    );
};

const AiStorytellerView = ({ state, handlers }) => {
    const { aiResponses, loading } = state;
    const { generateAIContent, generateImage, generateTTS, setErrorMessage } = handlers;
    const [prompt, setPrompt] = useState('');
    const [mode, setMode] = useState('autobiography'); // 'autobiography', 'image', 'tts', 'research'

    const handleSend = () => {
        if (!prompt.trim()) return;

        switch (mode) {
            case 'autobiography':
                generateAIContent(prompt, "Act as a professional biographer. Use the provided user text (which may be a journal entry, a memory, or an instruction) and expand it into a concise, engaging, first-person narrative paragraph suitable for an autobiography chapter.");
                break;
            case 'image':
                generateImage(prompt);
                break;
            case 'research':
                generateAIContent(prompt, "You are a research assistant providing factual, grounded information.", true); // useSearch = true
                break;
            case 'tts':
                generateTTS(prompt);
                break;
            default:
                setErrorMessage("Please select a valid AI mode.");
        }
        setPrompt('');
    };

    const handleKeyDown = (e) => {
        if (e.key === 'Enter' && !e.shiftKey) {
            e.preventDefault();
            handleSend();
        }
    };

    return (
        <div className="p-6 md:p-10 h-full flex flex-col">
            <h2 className="text-3xl font-bold text-gray-800 mb-6 flex items-center">
                <Brain className="w-6 h-6 mr-2 text-pink-600"/>
                AI Storyteller & Assistant
            </h2>

            {/* Chat Window */}
            <div className="flex-1 bg-gray-50 p-4 rounded-t-xl overflow-y-auto mb-4 border border-gray-200 h-96">
                <div className="space-y-4">
                    {aiResponses.length === 0 ? (
                        <div className="text-center text-gray-400 p-10">
                            Start a conversation! Try asking for an "Autobiography chapter," to "Generate image of..." or "Research..."
                        </div>
                    ) : (
                        aiResponses.map((msg) => (
                            <div key={msg.id} className={`flex ${msg.role === 'user' ? 'justify-end' : 'justify-start'}`}>
                                <div className={`max-w-3/4 p-3 rounded-xl shadow-md ${
                                    msg.role === 'user'
                                        ? 'bg-indigo-500 text-white rounded-br-none'
                                        : 'bg-white text-gray-800 rounded-tl-none border border-gray-200'
                                }`}>
                                    <p className="whitespace-pre-wrap">{msg.text}</p>
                                    {msg.imageBase64 && (
                                        <div className="mt-2">
                                            <img
                                                src={msg.imageBase64}
                                                alt="Generated AI Image"
                                                className="rounded-lg max-h-64 w-auto object-cover border border-gray-300"
                                            />
                                        </div>
                                    )}
                                    {msg.role === 'model' && msg.text && (
                                        <button
                                            onClick={() => generateTTS(msg.text)}
                                            className="mt-2 flex items-center text-sm font-semibold text-white bg-green-500 hover:bg-green-600 p-1.5 rounded-full"
                                            title="Read Aloud"
                                        >
                                            <Volume2 className="w-4 h-4 mr-1"/> Listen
                                        </button>
                                    )}
                                </div>
                            </div>
                        ))
                    )}
                    {loading && <LoadingIndicator/>}
                </div>
            </div>

            {/* Input Area */}
            <div className="bg-white p-4 rounded-b-xl shadow-lg border border-gray-200">
                <div className="mb-3 flex flex-wrap gap-2">
                    <ModeButton currentMode="{mode}" icon="{BookOpen}" label="Autobiography" mode="autobiography" setMode="{setMode}"/>
                    <ModeButton currentMode="{mode}" icon="{Image}" label="Generate Image" mode="image" setMode="{setMode}"/>
                    <ModeButton currentMode="{mode}" icon="{Star}" label="Research/Facts" mode="research" setMode="{setMode}"/>
                     <ModeButton currentMode="{mode}" icon="{Mic}" label="Read Aloud (TTS)" mode="tts" setMode="{setMode}"/>
                </div>
                <div className="flex items-center space-x-3">
                    <textarea
                        value={prompt}
                        onChange={(e) => setPrompt(e.target.value)}
                        onKeyDown={handleKeyDown}
                        rows="1"
                        placeholder={`Enter prompt for ${mode} mode...`}
                        className="flex-1 p-3 border border-gray-300 rounded-xl resize-none focus:ring-pink-500 focus:border-pink-500"
                        disabled={loading}
                    />
                    <button
                        onClick={handleSend}
                        className="bg-pink-600 hover:bg-pink-700 text-white p-3 rounded-full shadow-lg transition duration-300 disabled:opacity-50"
                        disabled={loading || !prompt.trim()}
                        title="Send Message"
                    >
                        <Send className="w-6 h-6"/>
                    </button>
                </div>
            </div>
        </div>
    );
};

const ModeButton = ({ label, mode, currentMode, setMode, icon: Icon }) => (
    <button
        onClick={() => setMode(mode)}
        className={`flex items-center px-3 py-1 text-sm rounded-full transition ${
            currentMode === mode
                ? 'bg-pink-500 text-white font-semibold'
                : 'bg-gray-200 text-gray-700 hover:bg-gray-300'
        }`}
    >
        <Icon className="w-4 h-4 mr-1"/>
        {label}
    </button>
);


// Placeholder components for other views
const PlaceholderView = ({ title, icon: Icon }) => (
    <div className="p-6 md:p-10 text-center">
        <div className="bg-white p-10 rounded-2xl shadow-xl max-w-lg mx-auto border-t-4 border-indigo-400">
            <Icon className="w-12 h-12 text-indigo-500 mx-auto mb-4"/>
            <h2 className="text-3xl font-bold text-gray-800 mb-4">{title}</h2>
            <p className="text-gray-600">
                This area is currently under construction. Future updates will allow you to add {title.toLowerCase()} data and visualize it here.
            </p>
        </div>
    </div>
);


// =========================================================================
// MAIN APPLICATION COMPONENT
// =========================================================================

const App = () => {
    const [view, setView] = useState('home');
    const [db, setDb] = useState(null);
    const [auth, setAuth] = useState(null);
    const [userId, setUserId] = useState(null);
    const [isAuthReady, setIsAuthReady] = useState(false);

    // Initialize Firebase and Authentication
    useEffect(() => {
        if (Object.keys(firebaseConfig).length === 0) {
            console.error("Firebase config is missing. Data persistence will not work.");
            // Proceed with a dummy setup if config is missing (for local testing without keys)
            setIsAuthReady(true);
            setUserId('local-dummy-user');
            return;
        }
        
        try {
            const app = initializeApp(firebaseConfig);
            const firestore = getFirestore(app);
            const firebaseAuth = getAuth(app);

            setDb(firestore);
            setAuth(firebaseAuth);

            // Authentication Listener
            const unsubscribeAuth = onAuthStateChanged(firebaseAuth, async (user) => {
                if (user) {
                    setUserId(user.uid);
                } else if (initialAuthToken) {
                    // Use custom token if available (provided by Canvas)
                    await signInWithCustomToken(firebaseAuth, initialAuthToken).catch(e => {
                        console.error("Custom token sign-in failed:", e);
                        signInAnonymously(firebaseAuth);
                    });
                } else {
                    // Sign in anonymously for a persistent ID
                    const anonymousUser = await signInAnonymously(firebaseAuth);
                    setUserId(anonymousUser.user.uid);
                }
                setIsAuthReady(true);
            });

            return () => unsubscribeAuth();
        } catch (error) {
            console.error("Firebase Initialization Error:", error);
            setUserId('error-user');
            setIsAuthReady(true);
        }
    }, []);

    const {
        journalEntries,
        aiResponses,
        loading,
        errorMessage,
        currentJournalEntry,
        setCurrentJournalEntry,
        setErrorMessage,
        saveJournalEntry,
        selectJournalEntry,
        deleteJournalEntry,
        generateAIContent,
        generateImage,
        generateTTS,
        journalAnalysis, // NEW
        analyzeJournalEntries, // NEW
        setJournalAnalysis, // NEW
    } = useLifeStory(db, auth, userId);

    const appState = { journalEntries, aiResponses, loading, currentJournalEntry, journalAnalysis }; // UPDATED
    const appHandlers = {
        saveJournalEntry,
        selectJournalEntry,
        deleteJournalEntry,
        setCurrentJournalEntry,
        setErrorMessage,
        generateAIContent,
        generateImage,
        generateTTS,
        analyzeJournalEntries, // NEW
        setJournalAnalysis, // NEW
    };

    const renderView = () => {
        if (!isAuthReady) {
            return (
                <div className="flex justify-center items-center h-screen">
                    <LoadingIndicator/>
                </div>
            );
        }

        switch (view) {
            case 'home':
                return <HomeView setView="{setView}"/>;
            case 'journal':
                return <JournalView handlers="{appHandlers}" state="{appState}"/>;
            case 'ai':
                return <AiStorytellerView handlers="{appHandlers}" state="{appState}"/>;
            case 'people':
                return <PlaceholderView icon="{Users}" title="People & Pets"/>;
            case 'memories':
                return <PlaceholderView icon="{Image}" title="Memories & Photos"/>;
            case 'yearbook':
                return <PlaceholderView icon="{Award}" title="Yearbook & Milestones"/>;
            case 'timeline':
                return <PlaceholderView icon="{Clock}" title="Life Timeline"/>;
            default:
                return <HomeView setView="{setView}"/>;
        }
    };

    return (
        <div className="min-h-screen flex flex-col md:flex-row bg-gray-50">
            {errorMessage && <ErrorMessage message="{errorMessage}" onClose="{()"> setErrorMessage(null)} />}
            
            {/* Sidebar Navigation (Always Visible) */}
            <Navigation isAuthReady="{isAuthReady}" setView="{setView}" userId="{userId}" view="{view}"/>
            
            {/* Main Content Area */}
            <main className="flex-1 pt-4 pb-20 md:pb-0 md:ml-64 overflow-y-auto">
                {renderView()}
            </main>

            {/* Global Tailwind Utility Classes for Dynamic Styling (Fixes Tailwind Purge issues) */}
            <div className="hidden">
                <div className="border-indigo-500 bg-indigo-100 text-indigo-600"></div>
                <div className="border-pink-500 bg-pink-100 text-pink-600"></div>
                <div className="border-green-500 bg-green-100 text-green-600"></div>
                <div className="border-violet-500 bg-violet-100 text-violet-600"></div>
                <div className="border-amber-400 bg-amber-50 text-amber-700"></div>
            </div>
        </div>
    );
};

export default App;

```

## Files, copy, and designs

* **`Conversation_Summary.md`** (Title: `Conversation Summary`): A markdown summary of the Life Story Application Development, including project goals, tech stack, implemented views (`Home`, `Journal`, `AI Storyteller`, `Placeholders`), and the debugging resolution for the Firebase Firestore import error.

## Where it lives

* Nowhere – only in this chat / Gemini Canvas workspace artifacts (`App.jsx`, `Conversation_Summary.md`, `autobiography-app`).
* Firestore paths coded inside `App.jsx`: `/artifacts/${appId}/users/${uid}/journal` and `/artifacts/${appId}/users/${uid}/ai_chats`.
* Unread external link: `https://g.co/gemini/share/5aa5e2af01d1` (Gemini share link).

## Connected to

* [[Life Story App]] / [[Autobiography and Journal App]] — the main application built in `App.jsx`.
* [[SouthDreams]] — user's overarching business/project hub.

## Brand and business decisions

* App name in UI: `LifeStory` ("Welcome to Your Life Story").
* UI theme/colors: Indigo primary, Pink for AI Storyteller, Violet for Journal Analysis, Amber for reflection prompts, Green for TTS/Timeline.

## Tools and services used

* React (JSX)
* Tailwind CSS
* Lucide React (`lucide-react`)
* Google Firebase (Firebase App, Firebase Auth, Firebase Firestore)
* Google Gemini API (`gemini-2.5-flash-preview-05-20`, `imagen-3.0-generate-002`, `gemini-2.5-flash-preview-tts`)
* Vercel / Netlify (mentioned in code comments as potential self-hosting options)

## Money potential

Probably not — currently built as a private, personal digital autobiography and journaling tool with no pricing or monetization discussed.

## Unfinished / broken

* Shared Gemini link `https://g.co/gemini/share/5aa5e2af01d1` could not be read by the browsing tool due to privacy/security restrictions.
* `deleteJournalEntry` in `App.jsx` only logs `"Simulating deletion of journal entry"` and uses `window.confirm`; it does not import or call `deleteDoc`.
* Self-hosting requires replacing the empty `GEMINI_API_KEY` and injected Firebase environment variables (`__app_id`, `__firebase_config`, `__initial_auth_token`).
* Four views (`People & Pets`, `Memories & Photos`, `Yearbook & Milestones`, `Life Timeline`) are placeholder components.

## Unique or duplicate

Unsure if duplicated elsewhere, though `App.jsx` and `Conversation_Summary.md` appear to carry over from earlier turns in this Canvas workspace.

## Next step

Copy and paste the text from `https://g.co/gemini/share/5aa5e2af01d1` directly into the chat if you still need it summarized.

## Keep rating

4 — Contains the complete, untruncated `App.jsx` code for the working Life Story React/Firebase/Gemini prototype.

```
